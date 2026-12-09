# HTTP and WebSocket API

| Interface | Purpose |
| --- | --- |
| `GET /` | Service identity and pointers to the interfaces below |
| `GET /healthz` | Process liveness |
| `GET /readyz` | Adapter, book, and background-task readiness |
| `GET /api/adapters` | Connection age, reconnects, gaps, and last errors |
| `GET /api/book-status` | Eligibility and freshness for every configured book |
| `GET /api/pairs` | Configured and observed `(exchange, pair)` roster, including cold start |
| `GET /api/opportunities/recent?limit=50` | Recent theoretical opportunity episodes, open ones first by start (`limit`: 1–500) |
| `GET /api/opportunities?limit=100&pair=BTC-USD&state=closed` | Stored episode history, newest first, with an opaque `cursor` for the next page; filters `from_ns`/`to_ns` (start, inclusive/exclusive), `pair`, `buy_exchange`, `sell_exchange`, `close_reason`, `state` (`open`/`closed`) |
| `GET /api/opportunities/export?max_rows=10000` | The same filters as a JSON Lines download (`max_rows`: 1–100,000) ending in an `end` record with row count, truncation, and a resume `next_cursor` |
| `GET /api/stats?window=1h` | Basic opportunity statistics |
| `GET /api/system/overview` | Uptime, all-time peaks, open episode count and all-time lifetimes |
| `GET /api/system/stats?window=1h` | Windowed aggregate statistics and episode lifetime p50/p90/max |
| `GET /api/system/timeseries?window=1h&bucket_seconds=60` | Chart buckets (`bucket_seconds`: 1–86,400) |
| `GET /api/pricing/depth?pair=BTC-USD` | Depth-walked venue VWAPs plus directed route ledgers through depth impact, taker fees and net spread (`pair` optional) |
| `GET /api/pricing/fill-rates?from_ns=...&to_ns=...` | Fill-rate counts per venue, pair, notional and side: the running session without a window, or persisted minute buckets summed over the whole minutes of `[from_ns, to_ns)`; optional `exchange` and `pair` filters |
| `GET /metrics` | Prometheus exposition |
| `WS /ws/live` | Initial state followed by live book/status/opportunity messages |

FastAPI's interactive schema is available at `http://127.0.0.1:8000/docs` while
the backend is running. Nanosecond timestamps are serialized as decimal strings so
JavaScript clients do not lose integer precision.

Canonical market and opportunity values are stored and transmitted as decimal strings.
Derived minute rollups and aggregate dashboard statistics use SQLite binary64 values for
efficient observability queries, so they are approximate and should not be used for
accounting or execution decisions.

USD and USDT are separate quote assets. ArbSync does not infer a conversion or parity between
them: `BTC-USD` is compared only with other `BTC-USD` books, while `BTC-USDT` remains a
separate market. The shipped configuration subscribes to Binance.US's USD markets so that all
three venues compare the same quote asset; its USDT symbols are still accepted and form their
own markets. Theoretical profit is reported in its pair's quote asset, and dashboard/API
profit totals are grouped by quote asset rather than added across currencies.

Opportunities are stored as **episodes**: one row per `(pair, buy venue, sell venue)` route from
the moment its spread crosses the threshold to the moment it stops, with the peak spread, the
size and profit at that peak, the spread at close and why it closed (`spread_closed`,
`book_ineligible`, `shutdown`, `orphaned`). A spread that rests across hundreds of book updates is one
episode, so counts and profit sums describe distinct dislocations, and every normally closed
episode has a lifetime measured on the monotonic clock. An episode a previous process left
open is marked `orphaned`: it keeps its count, contributes no lifetime, and must not appear as
currently open. An episode closes when its spread narrows, when a
leg's book is rejected, invalidated or disconnected, or at shutdown; a leg that merely ages past
the freshness threshold with no further events on either venue is noticed at the next event, so
a thin pair's lifetime can overrun by that gap. Schema version 4 adds stored fee/depth ledgers
and version 5 adds fill-rate buckets; versions 3 and 4 migrate in place, while versions before
3 drop earlier per-update rows on startup because they cannot be folded into episodes after the
fact; back up first if that
history matters. The earlier quote-currency migration likewise cleared Binance.US USDT rows
that had been labelled USD.

Depth pricing walks each eligible book to the volume-weighted average price for the configured
notionals (`100`, `1000`, `10000`, `50000` quote units by default), in exact decimal arithmetic.
When the subscribed depth cannot cover a notional the result is an explicit `insufficient_depth`
with the amount that was available, never a fabricated price. Every quote carries the venue's
`subscribed_depth_levels` (`5000` for Binance.US, whose snapshot is capped; `null` for Coinbase
and Gemini, which stream full books) because a fill rate on a capped book is not comparable
with one on a full book.

Fill rates come from periodic samples, off the ingestion path, of every configured book. Each
sample adds exactly one outcome to every (venue, pair, notional, side) row: `filled`,
`insufficient_depth` (with `insufficient_at_depth_cap` when the walked side held the venue's
full level cap, so the shortfall may be the cap rather than liquidity), or an `ineligible`
count under the canonical eligibility reason (`missing`, `uninitialized`, `too_old`, and so
on). A configured book that never initializes is therefore counted, never absent, and an
outage is never read as a depth shortfall. `fill_rate` is `filled / observations` over
eligible samples only (`null` when there were none) and `eligible_share` is
`observations / samples`; the raw counts are always alongside. Samples fall on a fixed grid
from process start; ticks the loop slept through are counted as `missed_samples`, not
backfilled. Counts are persisted as one-minute buckets per process session, so a window
spanning a restart sums both sessions and reports `coverage` below 1 for the gap, and
buckets from different roster, notional, cadence, depth-cap or age settings are reported as
separate `configurations` rather than merged. With an `exchange` or `pair` filter, `samples`,
`coverage`, and `sessions` count only the session minutes behind the returned rows.
`arbsync replay --serve` shows its own session's fill rates but never persists them beside live
buckets. `arbsync-prune` removes buckets with episodes.

Fee-aware route pricing keeps the tiers explicit. `spread_pct` and `theoretical_profit` remain
top-of-book theoretical values. For each configured quote budget, the buy leg is walked to that
notional and the sell leg is priced at exactly the acquired base quantity. The route ledger
records both depth-walked VWAPs, gross executable spread, measured depth impact, the configured
taker fee on each leg, fee impact, and net executable spread. Insufficient depth leaves executable and net
values `null`. All ledger numbers are decimal strings on the wire and in the episode's SQLite
`TEXT` document. There is no fee default: every configured venue must have a `taker_pct`, so a
missing schedule stops startup instead of silently treating a route as free.
