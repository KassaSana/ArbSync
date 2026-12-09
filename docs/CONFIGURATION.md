# Configuration

Runtime settings live in [`config.toml`](../config.toml). The `arbsync` command selects
configuration in this order: `--config PATH`, `ARB_CONFIG`, then `./config.toml`. It
does not silently fall back to packaged settings. Relative SQLite paths are resolved
from the selected configuration file's directory, so they do not change when the
application is launched from another working directory.

An installed package can generate a documented, loopback-only starting point:

```bash
arbsync --init-config ./config.toml
arbsync --config ./config.toml
```

Generation refuses to overwrite an existing file. Review the exchange symbols, CORS
origins, persistence limits, and freshness threshold before running it.

| Section | Controls |
| --- | --- |
| `detector` | Minimum spread percentage that emits an opportunity |
| `pricing` | Quote notionals walked to a VWAP, and the book sampling interval for fill rates |
| `fees` | Required per-venue taker percentages; optional maker percentages are validated but currently unused |
| `exchanges` | Exchange-native symbols to subscribe to |
| `server` | Bind address, port, SQLite path, and browser CORS allowlist |
| `persistence` | Batch size, flush interval, and bounded queue size |
| `order_books` | Maximum accepted age for otherwise trusted books |
| `reconciliation` | Full-cycle cadence, price/size confirmations, and recovery cooldown |
| `capture` | Bounded queue size for the capture writer |

Startup rejects invalid settings before opening exchange connections. Ports must be
between 1 and 65535; the detector threshold must be non-negative; persistence limits,
flush intervals, book age, reconciliation cadence, confirmation counts, and cooldown must
be positive. Supported exchange keys are `gemini`, `coinbase`, and `binance`. Symbols must
be nonblank and unique within an exchange after that exchange's normalization rules are
applied.

Environment variables used by the application:

| Variable | Purpose | Default |
| --- | --- | --- |
| `ARB_LOG_LEVEL` | Backend log level | `INFO` |
| `ARB_CONFIG` | Configuration file used when `--config` is absent | `./config.toml` |
| `ARB_HOST` | Explicit backend bind-address override | `config.toml`, or `0.0.0.0` when `PORT` is supplied |
| `ARB_CORS_ALLOWED_ORIGINS` | Comma-separated browser origins allowed to call the API | `server.cors_allowed_origins` from `config.toml` |
| `PORT` | Hosted-platform port override and external-bind signal | `server.port` from `config.toml` |
| `VITE_API_URL` | REST origin used by the dashboard; its scheme is converted for WebSockets | Local Vite proxy in development; hosted API in production |

Restart the backend after changing `config.toml` or these backend environment variables.

History is retained until explicitly pruned. See [SQLite maintenance](STORAGE.md)
for bounded pruning, disk-growth estimates, backups, vacuum, and migration precautions.
