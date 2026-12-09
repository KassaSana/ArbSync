# ArbSync

[![CI](https://github.com/KassaSana/ArbSync/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/KassaSana/ArbSync/actions/workflows/ci.yml)
[![Dependency audit](https://github.com/KassaSana/ArbSync/actions/workflows/dependency-audit.yml/badge.svg?branch=main)](https://github.com/KassaSana/ArbSync/actions/workflows/dependency-audit.yml)

ArbSync watches live order books on Gemini, Coinbase, and Binance.US and records when the
same market is priced differently between them. It prices each gap at the top of the book,
at the depth available, and after fees, stores it in SQLite, and streams it to a React
dashboard.

No API keys are required. ArbSync does not place trades.

In a four-hour live run on 2026-09-22, fees erased every gap. None of the 497 theoretical
episodes across the three venues had a positive net spread at any configured size
([analysis](docs/VALIDATION.md#stored-net-survival-2026-09-22)).

**Live demo:** [cross-exch-proj.vercel.app](https://cross-exch-proj.vercel.app) — the
dashboard is static, but its backend runs on a free tier that sleeps when idle, so the
first load can take up to a minute to connect. Everything below runs locally in a few
minutes without an account.

![ArbSync architecture](docs/architecture.svg)

## What it does

- Concurrent WebSocket ingestion with exchange-specific reconnect and recovery logic
- Snapshot/delta sequencing and explicit book eligibility checks
- Event-driven arbitrage detection using `Decimal` prices and sizes
- Bounded persistence and dashboard queues so slow consumers do not block ingestion
- FastAPI REST, WebSocket, health, readiness, and Prometheus interfaces
- A React/TypeScript dashboard for spreads, feed health, opportunities, and statistics
- Fixture replay, property-based tests, a connected-dashboard performance harness, and live-soak tooling

The default configuration tracks 9 assets on all 3 exchanges in USD: 27 exchange/pair
subscriptions forming 9 three-venue markets. See [`config.toml`](config.toml) for the
exact symbols.

## How data moves through the system

Recovery stays inside each exchange adapter because sequence semantics differ:
Binance.US aligns buffered deltas with a REST snapshot, Coinbase waits for a new
Level 2 stream snapshot, and Gemini resubscribes one pair's differential-depth stream for a
fresh snapshot.
The shared order-book module only accepts a continuous normalized stream.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a component-by-component walkthrough
of book eligibility, detection, persistence, live delivery, and dashboard state.

## Run locally

Prerequisites:

- Python 3.11 or newer
- Node.js 22.22.2+, 24.15.0+, or 26+ (the locked frontend tools do not support Node 23 or 25)
- npm
- [uv](https://docs.astral.sh/uv/) for locked Python environments

From the repository root, create an environment and start the backend.

```bash
uv sync --locked --extra dev
uv run arbsync --config config.toml
```

The API listens only on `http://127.0.0.1:8000` by default. Hosting platforms that
supply `PORT` use that port and bind to `0.0.0.0`; set `ARB_HOST` to override the bind
address explicitly. In a second terminal, start the dashboard:

```bash
cd dashboard
npm ci
npm run dev
```

Open `http://localhost:5173`. During development, Vite proxies REST and WebSocket
traffic to the local backend. Set `VITE_API_URL` when the backend uses another origin;
[`dashboard/.env.example`](dashboard/.env.example) shows the expected format.

## Reference

- [Configuration](docs/CONFIGURATION.md): `config.toml` sections and environment variables
- [HTTP and WebSocket API](docs/API.md): endpoints, and how episodes, depth pricing, and fill rates are defined
- [Hosted deployment](docs/DEPLOYMENT.md): reverse proxy, CORS, and rate limits

## Verify a change

Run backend checks from the repository root:

```powershell
uv run pytest -q server/tests
uv run mypy --strict
uv run ruff check server tools
uv run ruff format --check server tools
```

Install or run the same cross-platform checks as Git hooks:

```powershell
uv run pre-commit install
uv run pre-commit run --all-files
```

Run frontend checks from `dashboard/`:

```bash
npm run typecheck
npm run lint
npm run test
npm run test:coverage
npm run build
```

The backend suite covers protocol recovery, canonical book eligibility, detection,
persistence, API behavior, and capture/replay. CI runs tests with coverage,
strict type checking, linting, and the production dashboard build. The dated verification
baseline lives in [`docs/VALIDATION.md`](docs/VALIDATION.md).

## Benchmarks, capture, and replay

Record real traffic and replay it through the production pipeline without network
access. Version-2 replay schedules WebSocket frames, correlated snapshot completions,
connection boundaries, and book expiry on the recorded monotonic timeline; replaying the
same capture twice produces identical canonical transitions, lifecycle boundaries, and
detector outputs:

```bash
arbsync capture --duration 150s --output var/capture.jsonl.gz
arbsync replay var/capture.jsonl.gz
arbsync replay var/capture.jsonl.gz --serve
```

`--serve` streams the capture through the dashboard API at real-time pacing
(`--speed 2` doubles it), so the dashboard runs with no live backend. A
three-venue sample lives under
 [`server/tests/fixtures/captured/`](server/tests/fixtures/captured/README.md)
 and is replayed deterministically by the backend suite.

Capture artifacts use version 2 metadata to record lifecycle boundaries, snapshot
request provenance, and attempted/accepted/flushed/dropped frame counts. Replay
and research reject declared frame loss by default; legacy version-1 captures
remain readable with explicitly labelled legacy snapshot timing and missing lifecycle
provenance. Offline research
can explicitly opt into a lossy artifact with `--allow-lossy`, which is recorded
in its report metadata.

Performance evidence comes from the connected-dashboard harness
(`tools/profile_pipeline.py`), which drives the production adapters, handler, broadcaster,
SQLite writer, and a production-built dashboard in headless Chrome under modeled local
load. It is hardware-specific and does not represent live exchange or network
performance. See [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) for methodology and the
committed reports under
[`artifacts/benchmarks/performance/`](artifacts/benchmarks/performance/).
The live observer is documented there as well. The committed long-duration evidence is a
four-hour uninterrupted live soak of the current code from 2026-09-22, reviewed in
[`docs/VALIDATION.md`](docs/VALIDATION.md#live-soak-2026-09-22).

## Repository map

```text
server/arb/          Backend modules
  adapters/          Gemini, Coinbase, and Binance.US feed adapters
  api.py             HTTP/WebSocket interfaces and live broadcasting
  orderbook.py       L2 state and the canonical eligibility decision
  detector.py        Cross-exchange spread calculation
  persistence.py     Batched SQLite writes and statistics queries
  reconcile.py       Periodic live-versus-REST comparison
  main.py            Application wiring and task supervision
server/tests/        Unit, property, replay, and pipeline tests
dashboard/src/       React/TypeScript dashboard
tools/                Benchmark, replay, profiling, and soak utilities
artifacts/benchmarks/ Machine-readable results and live-run artifacts
docs/ARCHITECTURE.md Architecture and end-to-end application walkthrough
docs/BENCHMARKS.md   Benchmark and soak methodology
docs/RESYNC.md       Current recovery design decision
docs/VALIDATION.md   Verified behavior and remaining validation evidence
var/                  Ignored local database, logs, and temporary files
```

## Scope and limitations

Top-of-book `spread_pct` and `theoretical_profit` remain theoretical. Separately, each new
episode snapshots depth-walked executable prices and net spread after the configured taker
fees for each configured notional; those ledgers model measured book depth, not order
placement. They still exclude latency, inventory constraints, transfer and withdrawal
costs, rate limits, market movement after observation, and execution risk. ArbSync is an
observability project, not an execution engine or trading system.
Across the 2026-09-22 four-hour soak, none of the 497 theoretical episodes on all three
venues had a positive stored net spread at any configured notional (best: −0.18% at 100);
the observed venue price differences (p50 0.13%) are smaller than the venue fee differences.
The stored-ledger analysis and the command that reproduces it are in
[`docs/VALIDATION.md`](docs/VALIDATION.md#stored-net-survival-2026-09-22).

Long-duration evidence is a single four-hour uninterrupted live soak on one workstation.
It establishes reconnect and scoped pair recovery, sequence continuity, the 60-second
freshness threshold, and the absence of short-horizon memory growth; it does not rule out slower growth or
daily-cycle effects, and it exercised a lightweight WebSocket consumer rather than real
browser clients. The remaining gaps are listed in
[`docs/VALIDATION.md`](docs/VALIDATION.md#remaining-validation-gap).

## Contributing and support

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, checks, and review expectations,
and follow the [code of conduct](CODE_OF_CONDUCT.md). Use the repository's issue
templates for bugs, protocol correctness, and feature requests. Report vulnerabilities
privately using [SECURITY.md](SECURITY.md), which also defines supported versions.
User-facing changes are in [CHANGELOG.md](CHANGELOG.md); versioning and candidate
checks are defined in the [release process](docs/RELEASING.md).

## License

ArbSync is licensed under the [Apache License 2.0](LICENSE). See the
[dependency license audit](docs/DEPENDENCY_LICENSES.md) for the compatibility review
of the current Python and dashboard dependency sets.
