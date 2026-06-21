# Design Decisions & Trade-offs

This system runs two competing workloads over a single dataset: **reads** (the
suggestions fired on every keystroke) and **writes** (the count updates triggered
on every submit). Reads dominate writes by roughly **5–10:1**. Almost every
decision below follows from two facts — we optimize the read path while keeping
writes cheap, and suggestion data is approximate popularity, so it *tolerates
staleness*.

## Why cache at all (the Pareto argument)

Sizing the load: ~10M daily active users × ~4 searches/day ≈ **460 writes/s**
average; at ~5 suggestion reads per search that's ~**2,300 reads/s** average and
~**7k/s** at peak. Query popularity follows a **Zipf distribution** — a small set
of prefixes serves most of the traffic. Caching just that hot set yields a high
hit rate and keeps the bulk of reads off the database. Without a cache, every
keystroke becomes a prefix scan + sort on Postgres, and p95 latency degrades
badly under load.

## Cache topology: global and distributed

- **Local vs. global → global.** A single shared cache means one copy of each
  entry and one place to invalidate it. Per-node local caches would duplicate
  data and require cross-node invalidation (broadcast or poll) just to stay
  coherent.
- **Single vs. distributed → distributed (3 Redis nodes).** A single node could
  handle this dataset and QPS comfortably. We distribute it for **fault
  tolerance** and headroom, not raw throughput: if one node goes down we lose
  only 1/3 of the cache (not all of it), which avoids a full stampede back to the
  database.

## Routing: consistent hashing

Because cache nodes hold *different* keys, routing has to be deterministic per
key — round-robin can't work, because it loses track of *where* a key lives.
Plain `hash % N` is deterministic, but it remaps almost every key whenever `N`
changes (a node added or removed). A **hash ring with virtual nodes** remaps only
~K/N keys on a membership change. The trade-off is more code than `% N`, but it
stays stable as the cluster changes size. (The app tier itself is stateless, so
it sits behind an ordinary round-robin load balancer.)

## Eviction: LRU

Hot prefixes are re-hit constantly, so **LRU** naturally keeps them resident and
evicts the rare long tail. LFU would fit a stable Zipf popularity curve slightly
better, but it needs an aging factor — otherwise an old viral query squats
forever on its accumulated count. That extra complexity isn't worth it here,
especially since the short TTLs (below) mean eviction rarely fires in the first
place.

## Invalidation: write-around + short TTL

- A single count change can stale many prefix entries spread across nodes.
  Rather than track those dependencies, we bound staleness with a short **TTL**
  (~45s for suggestions, ~8s for trending, jittered to avoid synchronized
  expiry/stampede). This costs nothing to maintain.
- **Write-around:** a search updates the *store*, not the cache; the cache refills
  lazily on the next read miss. We avoid **write-through** because each cached
  value is a computed top-10 — recomputing it on every write (most of which don't
  even change the ranking) would be wasted work.
- **Targeted invalidation** was deliberately skipped: the complexity isn't
  justified when a short TTL already covers freshness.

## Consistency: eventual (PA/EL)

Suggestion data is approximate popularity, so staleness is harmless — but latency
and availability are not. Framed in PACELC terms: during a **partition** we prefer
availability and serve stale data rather than error (**PA**); in **normal
operation** we prefer latency and serve from cache rather than re-check the DB
(**EL**). The synchronous `Searched` response is just an *acknowledgement*; the
count update behind it happens asynchronously.

## Writes: write-back batching

`POST /search` increments an in-memory map and returns immediately. That buffer
aggregates duplicate queries and flushes on **size or interval**, whichever comes
first, as a single additive UPSERT (`count = count + EXCLUDED.count`, so
concurrent flushes *add* instead of clobbering each other). In practice this
collapses ~20k searches into a few thousand rows across ~10 transactions.
**Trade-off:** a crash loses at most one un-flushed window — acceptable for
approximate, self-healing counts. True durability would require a WAL or a
durable queue (Kafka / Redis Streams).

## Store: PostgreSQL

The workload *looks* write-heavy, which would normally argue for a
write-optimized LSM / NoSQL store. But batching already cut DB writes ~60×,
removing that pressure — so we use **Postgres** and get a B-tree index that serves
`LIKE 'pre%'` range scans, ACID guarantees for the count truth, and read replicas
for scaling. We'd switch to an LSM store (e.g. Cassandra) only if writes were
un-batchable and massive, or if we needed sharding plus quorum. (An LSM store
writes to a memtable + WAL, flushes to immutable SSTables, and compacts them —
our app-layer batch buffer is the same idea one level up. Redis, the cache, is the
one NoSQL store we do use.)

## Replication & quorum

Writes go to the **master**; cache-miss reads can go to **async read replicas**
for read scaling and failover, at the cost of bounded replication lag (acceptable
given our consistency stance). Quorum tuning (`R + W > N` for strong consistency)
is a leaderless-store concern — with Postgres we don't tune it, but a Cassandra
variant would use low R/W values to match the PA/EL choice above.

## Serving: trie with lazy top-k

Suggestions come from an in-memory **trie**, giving O(prefix length) lookups. We
precompute a candidate pool only for **short prefixes (≤3 chars)** — there are few
of them and they're the broadest/hottest; longer prefixes are computed on demand.
We deliberately do **not** precompute every prefix (that would be tens of millions
of nodes). Counts and recency are read live, so the same structure serves both
ranking modes.

## Ranking: count vs. hybrid (recency)

- **count** (basic): sort purely by all-time `count`.
- **hybrid**: `w_pop · log(count) + w_rec · recent_score`. The `recent_score`
  increments per search and **decays exponentially** (1-hour half-life), so a
  short-lived spike fades instead of ranking forever (the same aging idea LFU
  would need). Decay is applied at read time for trending, so quiet queries drop
  off on their own. Freshness here comes from the short TTL, not from extra
  invalidation.

## Summary

| Topic | Decision | Rejected alternative |
|---|---|---|
| Caching | cache reads | no cache → DB-bound p95 |
| Locality | global | local → duplication + coherence |
| Topology | distributed (3) | single → SPOF/stampede |
| Routing | consistent hashing | round-robin (no locality), `%N` (mass remap) |
| Eviction | LRU | LFU (needs aging) |
| Invalidation | write-around + short TTL | write-through (costly), targeted (complex) |
| Writes | write-back batching | sync per-write (DB-bound) |
| Store | PostgreSQL | NoSQL/LSM (unneeded after batching) |
| Consistency | eventual / PA-EL | strong (latency cost) |
| Serving | trie + lazy top-k | full precompute (waste), DB-only (slow) |
| Ranking | count + decayed hybrid | raw recent counter (over-ranks spikes) |

## Known limits

- A single scorching-hot prefix still lands on one node (the classic **hot-key
  problem**) — mitigating it would need hot-key replication or an L1 cache.
- A crash loses ≤1 flush window of counts.
- Trie recency is approximate between periodic rebuilds.
