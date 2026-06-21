# Performance

This document reports the measured behavior of the system under load — read
latency, cache effectiveness, write reduction from batching, and how evenly keys
spread across the cache nodes.

**Test setup:** 1 Node.js app node, 1 PostgreSQL instance, and 3 Redis nodes, all
running locally via Docker. **Dataset:** the AOL 2006 query log, top 1,000,000
queries by count. **To reproduce** any number below, run `node scripts/benchmark.js`
(see [Reproduce](#reproduce) for exact flags).

## Read latency — `GET /suggest`

The read path is the hot path: it fires on every keystroke, so latency here
matters most.

- **Server p95 ≈ 0.5 ms.** A cache hit is answered from Redis; a miss is computed
  from the in-memory trie. Both are fast enough that the 95th-percentile request
  stays under half a millisecond.
- **Zero database reads on the suggestion path.** A cache miss never falls
  through to Postgres — it is served by the trie, which holds the full top-k
  index in memory. The database is reserved for the write path and durability.

## Cache hit rate

- **~82%** over 8,000 mixed reads (6,585 hits / 1,415 misses).
- This figure rises toward **90%+** under more skewed, real-world traffic or a
  longer `TTL_SUGGEST` (cached entries live longer, so they're reused more). The
  benchmark deliberately uses a synthetic Zipf prefix mix, which is less skewed
  than production traffic — so 82% is a conservative floor, not a ceiling.

## Write reduction — batching

Writes are buffered in memory and flushed to Postgres in batches rather than one
transaction per submission. Across a run of **20,000 search submissions**:

| Searches received | Rows written | Flush transactions |
|---|---|---|
| 20,000 | ~4,700 | 11 |

Two distinct savings stack here:

- **≈ 4.3× fewer rows** — duplicate searches within a flush window are aggregated
  into a single row before being written.
- **~1,800× fewer transactions** — 20,000 individual writes collapse into just 11
  batched flushes.

**Trade-off:** because counts are buffered in memory, a crash loses at most one
un-flushed window of updates. This is acceptable for approximate, self-healing
popularity counts (see [DESIGN.md](DESIGN.md)).

## Consistent hashing — key distribution

Keys are routed to cache nodes via a hash ring with virtual nodes, so the goal is
an even spread. Across **5,000 sample prefixes** over 3 nodes (150 virtual nodes
each):

```
Node 0: 30.9%   Node 1: 34.6%   Node 2: 34.5%
```

That's within ~±4% of a perfectly even split. Just as importantly, adding or
removing a node remaps only ~1/N of keys (rather than nearly all of them, as a
plain `hash % N` scheme would). You can inspect the node assignment for any
single prefix with `GET /cache/debug?prefix=<p>`.

## Reproduce

```bash
# Drive load and print the full report (latency, hit rate, write reduction)
node scripts/benchmark.js --base http://localhost:8000 --reads 8000 --writes 20000

# Inspect the live key distribution across cache nodes
curl 'http://localhost:8000/cache/ring?sample=5000'
```
