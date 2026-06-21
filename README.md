# Search Typeahead System

![architecture](screenshots/architecture.png)

A search-autocomplete service that suggests popular queries as you type. As a
user types a prefix, the service returns the top-10 most relevant completions
with sub-millisecond latency; when a user submits a search, the service records
it so that future suggestions reflect real-world popularity.

The system is built around one core tension: **reads dominate writes ~5–10:1**
(every keystroke is a read, only submits are writes), and suggestion data
tolerates some staleness. Every design choice optimizes the read path while
keeping writes cheap:

- **Reads** are served from a distributed cache (3 Redis nodes, routed by
  consistent hashing) backed by an in-memory **trie** for top-k prefix lookups.
  A cache miss falls through to the trie — never to the database.
- **Writes** are buffered in memory and flushed to **PostgreSQL** in batches
  (write-back), collapsing tens of thousands of submissions into a handful of
  transactions.
- **Ranking** offers two modes: all-time `count`, and a recency-aware `hybrid`
  score that decays exponentially so short-lived spikes fade over time.

**Stack:** Node.js (Express) · PostgreSQL · 3 Redis nodes · vanilla JS UI.

Deeper rationale and trade-offs live in [DESIGN.md](DESIGN.md); measured numbers
(latency, hit rate, write reduction) are in [PERFORMANCE.md](PERFORMANCE.md).

## Prerequisites

- **Node.js** (v18+) and npm
- **Docker** + Docker Compose (for Postgres and the 3 Redis nodes)

## Quick start

```bash
docker compose up -d                       # start Postgres + 3 Redis nodes
cp .env.example .env                        # default config works out of the box
npm install                                 # install dependencies

node scripts/loadDataset.js --synthetic 120000   # seed 120k queries, no download
npm start                                         # runs backend/server.js on port 8000
open http://127.0.0.1:8000                         # open the UI
```

`--synthetic N` generates `N` plausible queries locally so you can run the whole
system without downloading anything. To use the real dataset instead, see
[Dataset](#dataset) below.

**Ports:** the app listens on **8000**. Postgres is exposed on host port **5433**
(not the default 5432, to avoid clashing with a native Postgres install), and the
three Redis cache nodes are on **6390 / 6391 / 6392**. All of this is configurable
in `.env`.

To tear everything down: `docker compose down` (add `-v` to also delete the
Postgres data volume).

## Dataset

The realistic dataset is the **AOL 2006 query log** — ~35.4M real searches that
aggregate to ~4.1M distinct queries (counts derived by aggregation). We load only
the **top 1,000,000 by count**, since the full set makes the in-memory trie
unnecessarily large for little benefit.

```bash
# 1. Download and unpack the raw query logs
curl -L -o files/aol.zip "https://archive.org/download/AOL_search_data_leak_2006/AOL_search_data_leak_2006.zip"
unzip -o -j files/aol.zip "AOL-user-ct-collection/*.txt.gz" -d files/aol_data

# 2. Aggregate raw logs into (query, count) pairs (high memory; --min-count drops rare queries)
node --max-old-space-size=4096 scripts/loadDataset.js --dir files/aol_data --min-count 2 --out files/aol_agg.tsv

# 3. Load the top 1M aggregated queries into Postgres + the trie
node scripts/loadDataset.js --agg-file files/aol_agg.tsv --top 1000000 --min-count 3
```

If you don't want the download, `node scripts/loadDataset.js --synthetic N`
produces a synthetic dataset of any size with no external dependencies.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/suggest?q=<prefix>&mode=count\|hybrid` | Top-10 prefix matches. `count` ranks by all-time popularity; `hybrid` blends popularity with recency. |
| POST | `/search` `{"query":"..."}` | Records a search. Returns `{"message":"Searched"}` immediately and buffers the count update asynchronously. |
| GET | `/trending?n=10` | Top trending queries by decayed recent score (recency-weighted, so spikes fade). |
| GET | `/cache/debug?prefix=<p>` | Inspect routing: which cache node owns a prefix, and whether it was a HIT or MISS. |
| GET | `/cache/ring?sample=N` | Key distribution across the cache nodes (consistent-hash balance). |
| GET | `/metrics` | Operational stats: cache hit rate, DB read/write counts, write-reduction factor, and p50/p95 latency. |

### Benchmark

Drive synthetic load and print a performance report (latency, hit rate, write
reduction, ring distribution):

```bash
node scripts/benchmark.js --reads 8000 --writes 20000
```

## Project layout

```
backend/   server.js        — Express app + routes
           config.js        — env-driven configuration
           consistentHash.js— hash ring with virtual nodes (cache routing)
           cache.js         — distributed Redis cache client
           trie.js          — in-memory prefix trie with lazy top-k
           store.js         — PostgreSQL access (source of truth)
           writeBuffer.js   — write-back batching buffer
           ranking.js       — count vs. hybrid scoring
           trending.js      — decayed recency tracking
           metrics.js       — counters + latency percentiles
scripts/   loadDataset.js   — seed data (synthetic or AOL log)
           benchmark.js     — load generator + report
frontend/  index.html       — UI markup + styles
           app.js           — debounced suggestions, keyboard nav, trending
```
