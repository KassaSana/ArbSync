# Changelog

## Unreleased

### Fixed

- Start the API on Python 3.11, where pydantic rejects `typing.TypedDict`.
- Record failed REST snapshot fetches with request provenance and replay their failure and
  reconnect timing. Older captures can infer a known failure from its disconnect reason;
  the previously truncated ARB-047 capture now replays from its first connection.
- Compare reconciliation prices by best level and shared-range price set, and size over
  that same range, so sparse-book shifts no longer look like widespread price drift.
- Recover one Gemini pair by unsubscribing and resubscribing its depth stream on the open
  socket instead of reconnecting the venue, for both sequence gaps and confirmed
  reconciliation drift. A rejected step, no snapshot within 10 s, or more than three
  resyncs of one pair in a minute still falls back to a full reconnect.
- Keep venue-comparison route economics coherent with canonical book eligibility and
  live-feed state, reject out-of-order pricing responses, and label stale cached pricing
  instead of presenting it as current route economics.

### Removed

- The detector microbenchmark and synthetic websocket benchmark (`tools/benchmark.py`,
  `tools/bench_e2e.py`) and their `artifacts/benchmarks/results.json`. Their committed
  figures predated episodes and depth/fee ledgers; `tools/profile_pipeline.py` is the
  performance harness.

### Correctness

- Accept crash-recovered episodes with `close_reason="orphaned"` on the API and
  dashboard. They were still open when the previous process died, so their
  lifetime stays unknown and they must not appear as currently open.
- Price each executable route by spending the quote notional on the buy venue and
  selling exactly the acquired base quantity, rather than independently spending the
  same quote amount on both legs.
- Broadcast book ineligibility before later snapshots and preserve snapshot ordering,
  so clients cannot retain or revive a quote the backend has rejected.
- Reconcile minute rollups from canonical episode rows after updates, and prevent an
  older statistics response from replacing a newer dashboard request.
- Count schema-v4 `opportunity_episodes` in the connected-dashboard profiler so a completed
  run can produce its report instead of failing on the removed legacy table.
- Validate the offline lead/lag estimator: select the lag by `argmax |U(θ)|` on a symmetric
  grid, never report a correlation outside `[-1, 1]` or a zero-overlap lag as a result,
  and return explicit `insufficient_data` and `not_identifiable` statuses with reasons.

### Added

- Audit tools for Coinbase single-product Level 2 resubscription and Binance.US books at
  the REST snapshot's exact update id, with timing and alignment limits reported in
  `docs/VALIDATION.md`.
- Verify every Gemini book about once a second against Gemini's own `@depth20` top-20
  snapshot at exactly the same update id; a disagreement invalidates the book and
  resubscribes only that pair. Outcomes are counted in `arb_book_verifications_total`.
  Gemini is no longer REST-reconciled, because its REST book retains levels the stream has
  deleted (see the ARB-047 evidence). If verification stops arriving for 30 s the venue
  reconnects with cause `verification_stalled` rather than staying trusted unchecked.
- Binance.US resynchronizes a single pair over its open socket after a sequence gap or a
  confirmed reconciliation drift instead of reconnecting the whole venue, keeping its
  other books eligible; a full reconnect remains the bounded fallback.
  `arb_adapter_pair_resyncs_total` counts scoped resyncs by trigger. This resolves the
  0.1.0 known limitation of whole-stream Binance.US recovery.
- The soak observer probes host connectivity with a bounded TCP connect alongside every
  sample, labels each sample by host link and backend state, summarizes contiguous outage
  windows, and records the pair-resync counter, so a host network outage is no longer
  attributed to the backend by hand.
- Filtered opportunity history: `GET /api/opportunities` pages stored episodes newest first
  with an opaque cursor that never repeats a row or admits rows written after the first page
  (state is read per page, so an episode closing mid-walk can leave a `state=open`
  traversal), and filters for start-time range, pair, buy venue,
  sell venue, close reason, and open/closed state; `GET /api/opportunities/export` streams
  the same filters as bounded JSON Lines (up to 100,000 rows) ending in an `end` record
  with truncation and a resume cursor. Decimal strings and quote units are preserved.
  Page queries run under a SQLite work budget; exports are serialized and release their slot
  on disconnect or a 30-second stalled reader. A new History
  dashboard view drills into the API with Load more and export.
  `tools/perf_history.py` measures page and export cost on a representative database.
- `arbsync capture` records real three-venue traffic (WebSocket texts plus REST
  snapshot payloads) to gzipped JSONL through a bounded non-blocking writer, and
  `arbsync replay` replays it through the production adapters, books, and detector
  with no network access. Replaying a capture twice yields identical transitions
  and detector outputs; `replay --serve` drives the dashboard from a capture.
  A 150-second three-venue sample is committed under
  `server/tests/fixtures/captured/`. Capture files use plain JSONL or gzip;
  zstd stays a future option.
- Store one opportunity episode per route dislocation, including peak and close state,
  lifetime, and crash-recovered `orphaned` closure (SQLite schema version 3).
- Walk eligible L2 books for configured quote notionals, expose venue VWAP/fill-rate
  results and explicit insufficient depth, and price sells using matched base quantity.
- Research lead/lag rows carry window-stability and shifted-surrogate null diagnostics,
  `--min-overlap`, `--windows`, and `--null-surrogates` settings, and a one-at-a-time
  `lead_lag_sensitivity.jsonl` dataset (`--no-sensitivity` skips it).
- Persist exact-string schema-v4 pricing ledgers that separate top-of-book theoretical,
  gross depth-executable, fee impact, and net executable spread. The dashboard opportunity
  feed shows peak theoretical values, the first notional's stored net spread, and lifetime.
- Observe each route leg's local receipt age and the legs' absolute skew without gating
  on them: `arb_route_open_leg_age_seconds` and `arb_route_open_age_skew_seconds`
  histograms at episode open, `buy_age_ms`/`sell_age_ms`/`age_skew_ms` on
  `/api/pricing/depth` routes, and research datasets `route_leg_ages.jsonl`,
  `age_skew_bands.jsonl`, and `age_skew_gate_sensitivity.jsonl` with configurable
  `--age-bands-ms` and `--skew-bands-ms`.
- Research-only net-executable intervals: replay exposes a book observer hook, and
  `tools/research.py` re-prices every affected route from matched depth and explicit
  taker fees on each canonical book change, writing `net_intervals.jsonl` and
  `net_interval_sensitivity.jsonl` (threshold, hysteresis, delay, and halved-fee
  variants) with theoretical-episode overlap; research reports are now `version` 4.
  `tools/perf_net_intervals.py` measures the observer's cost against the periodic
  sampler and a synthetic deep book. Live episode semantics and SQLite are unchanged.
- Complete, windowed fill-rate statistics. Every sample counts every configured book,
  including missing and never-initialized ones, with ineligible samples kept by canonical
  reason and separate from insufficient depth (and depth-cap shortfalls flagged). Samples
  follow a fixed per-session grid with `missed_samples` counted, persist as one-minute
  buckets per session (SQLite schema version 5), and `/api/pricing/fill-rates` accepts
  `from_ns`/`to_ns`/`exchange`/`pair` to sum them over whole minutes, grouped by a
  configuration fingerprint with session and `coverage` provenance. `arbsync replay
  --serve` now samples fill rates in memory without persisting them as live buckets, and research writes `venue_fill_rate_minutes.jsonl`
  with fill-rate provenance in `report.json` (`version` 5).

### Evidence

- Gemini's stream-built books matched Gemini's own top-20 snapshots exactly at all 21,797
  aligned update ids of a 45-minute capture, and every Gemini trade printed at a price the
  stream showed. The recurring Gemini "drift" is stale levels in Gemini's REST book, which
  never traded, not divergence of the stream; this corrects the ARB-046 diagnosis. See
  `docs/RESYNC.md` and `tools/gemini_book_audit.py`.
- A four-hour uninterrupted live soak of the current code (2026-09-22, commit `012537c`)
  completed with 241/241 ready samples, zero sequence gaps, zero restarts or background
  failures, every book eligible in every sample, two Binance.US scoped pair resyncs with no
  venue reconnect, and no net-positive stored route at any notional. It supersedes the
  2026-09-16 soak as current evidence; see `docs/VALIDATION.md`.

### Upgrade notes

- `arb_adapter_reconnects_total{reason=...}` now names the cause of each reconnect
  (`confirmed_drift`, `sequence_gap`, `invalid_book`, `transport_error`, ...) instead of an
  exception class such as `RuntimeError`; update dashboards or alerts that matched the old
  values.
- Startup adds the `idx_episodes_close_start` index to existing schema-version-4
  databases in place (about 1.8 seconds per million episodes measured); the schema version
  is unchanged.
- Schema version 3 replaces legacy per-update opportunities with episodes and cannot fold
  old rows into episode lifetimes; startup drops that legacy history. Schema version 4
  migrates version 3 in place by adding stored pricing ledgers. Back up first if history
  matters.
- Schema version 5 adds the fill-rate session, tick, and minute-bucket tables; versions 3
  and 4 migrate in place and keep their episodes. `arbsync-prune` also removes fill-rate
  buckets for whole minutes before the cutoff.
- `/api/pricing/fill-rates` rows now cover the whole configured roster and add `samples`,
  `insufficient_depth`, `insufficient_at_depth_cap`, per-reason `ineligible`, and
  `eligible_share`; `fill_rate` is `null` when a row had no eligible sample.
- Every configured exchange now requires a `fees.<exchange>.taker_pct` entry. There is no
  implicit zero-fee default.
- Research reports are now `version` 2. The Fisher confidence interval fields were removed
  from `lead_lag.jsonl` because they were invalid for dependent, grid-selected estimates;
  regenerate any earlier lead/lag output.
- Research reports are now `version` 3, adding the route leg age datasets and their band
  settings to `measurement`; existing dataset rows are unchanged.
- Research reports are now `version` 5, adding `venue_fill_rate_minutes.jsonl` and a
  `measurement.fill_rates` provenance block; `venue_fill_rates.jsonl` rows gain the
  per-reason and depth-cap counts and now include never-eligible configured books.

### Performance

- Price only the requested route when snapshotting an episode ledger instead of walking
  every directed venue route and filtering afterward.
- Drain capture files in bounded batches with file I/O and gzip compression off the asyncio
  event loop; queue capacity and overload-drop behavior are unchanged.

## 0.1.0 — 2026-09-17

First public alpha. Detection-only: ArbSync observes public order books and reports
theoretical cross-exchange spreads; it does not trade.

### Added

- Public Gemini, Coinbase, and Binance.US L2 ingestion, exchange-owned recovery,
  canonical eligibility checks, and theoretical matching-market detection.
- React monitoring dashboard, REST/WebSocket APIs, readiness and Prometheus metrics.
- Bounded SQLite opportunity persistence, approximate minute statistics, and the
  explicit `arbsync-prune` maintenance command.
- Installed `arbsync` command with explicit configuration selection and safe example
  generation outside a repository checkout.
- Synthetic replay, connected-dashboard profiling, and live-soak observation tools.
- `tools/fee_survival.py` charges stored opportunities an assumed taker fee on both
  legs and counts survivors once per distinct resting-quote pair. Applied to the
  four-hour soak, no opportunity survives retail fees; the analysis is recorded in
  [validation status](docs/VALIDATION.md).
- Contribution, security, license, dependency-audit, and maintenance documentation.

### Correctness and reliability

- Preserve USD and USDT as different markets. Opportunities require matching base
  and quote assets; profit aggregates are grouped by quote currency. The shipped
  configuration subscribes to Binance.US's USD markets, and the adapter normalizes
  `…USD`, `…USDC`, and `…BUSD` symbols to hyphenated canonical pairs, so all three
  venues compare the same nine USD markets; USDT symbols still form their own market.
- Exclude disconnected, stale, incomplete, crossed, and discontinuous books from
  detection and dashboard spreads. Invalid snapshots require adapter resynchronization.
- Confirm repeated reconciliation mismatches before recovery to reduce false reconnects
  caused by non-atomic REST and stream observations.
- Fail closed after persistence-worker failure and keep shutdown bounded. Report
  unexpected WebSocket sender errors and retain bounded per-client delivery.
- Validate runtime settings and incoming dashboard payloads; recover pair rosters
  during cold start and reconnects.
- Shut down in dependency order: adapters and the reconciler are awaited before the
  broadcaster closes, so their final disconnected statuses reach connected clients,
  and a closed broadcaster no longer respawns its flush loop.
- Decode exchange price levels through one shared boundary so the decimal-string
  guarantee is a single function rather than a convention at twelve call sites.

### Verification

- A four-hour uninterrupted live soak against all 27 configured books completed on
  2026-09-16: no restart, zero sequence gaps across 1.57 million events, RSS +7.4 MiB
  start to end, and full recovery from a seven-minute host network outage. The reviewed
  report and its two follow-up tickets are in [validation status](docs/VALIDATION.md).
- Backend coverage is gated at 85% over the whole package (94% measured); dashboard
  coverage is gated at 75% over every source file (83% measured). Both run in CI on
  Windows and Ubuntu.
- The CI attribution check survives force-pushed branches, so rebased dependency
  updates are judged on their content.

### Upgrade and deployment notes

- **Legacy history:** startup clears opportunity history from the old schema that
  mislabeled Binance.US USDT opportunities as USD. Back up an older database before
  upgrading; discarded rows cannot be treated as valid USD accounting history.
- Canonical prices, sizes, spreads, and profits remain decimal strings. Derived
  statistics use approximate SQLite `REAL` values.
- The unauthenticated uptime-reset route has been removed. Local binding defaults
  to loopback; public deployments require the documented proxy and origin controls.
- Retention is opt-in through explicit pruning; upgrading does not start automatic
  history deletion on a schedule.
- The Python distribution is named `arbsync`, matching the command; the import package
  is `arb`. Built artifacts are `arbsync-0.1.0-py3-none-any.whl` and `arbsync-0.1.0.tar.gz`.
- The dashboard toolchain now requires Node.js 22 or newer (Vite 8, jsdom 30); the
  dashboard package declares this in its `engines` field. The backend requires Python
  3.11 or newer as before, and its suite has been run on 3.11 through 3.14.

### Known limitations

- Opportunities exclude fees, slippage, latency, inventory, and execution risk.
  ArbSync does not place trades or convert between quote currencies.
- Long-duration evidence is a single four-hour run on one workstation. It establishes
  recovery behavior and the absence of short-horizon leaks; it does not rule out slower
  growth or daily-cycle effects, and it exercised only the observer's lightweight
  WebSocket consumer rather than real browser clients.
- The Binance.US adapter resynchronizes its whole stream when one pair's drift is
  confirmed, so all its books leave detection for the recovery interval (13.9 s observed).
- See [validation status](docs/VALIDATION.md) for exact evidence and unresolved gaps.

See [the release process](docs/RELEASING.md) for versioning and publication checks.
