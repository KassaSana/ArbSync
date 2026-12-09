# Hosted deployment

Binding to `0.0.0.0` exposes the service beyond the local machine. Put it behind a TLS-
terminating reverse proxy; direct public Uvicorn exposure is not a supported deployment.
Set `ARB_CORS_ALLOWED_ORIGINS` to the exact `https://` origins that host the dashboard
(for example, `https://dashboard.example.com`). Wildcards, paths, and query strings are
rejected so the browser allowlist cannot accidentally expand to every site. Same-origin
deployments can leave the list empty.

Configure the proxy to:

- Redirect HTTP to HTTPS and forward `X-Forwarded-Proto` and `X-Forwarded-For` only from
  trusted proxy addresses.
- Limit HTTP request bodies to 64 KiB or less. ArbSync's public API is read-only and does
  not accept uploads.
- Cap concurrent connections and WebSocket connections per client/IP, apply an idle timeout
  (60 seconds is a reasonable starting point), and preserve WebSocket upgrade headers.
- Apply a per-IP rate limit to REST and WebSocket handshakes. Start conservatively (for
  example, 60 REST requests/minute and 10 WebSocket handshakes/minute) and tune from proxy
  telemetry; health checks may need a separate allowance.
- Use upstream connect and response-header timeouts around 5 seconds, plus an appropriate
  streaming/WebSocket idle timeout. Do not buffer WebSocket traffic.

The uptime-reset control route was removed: uptime now represents the process lifetime.
These controls reduce exposure but do not make market data, theoretical opportunities, or
the dashboard suitable for trading or accounting decisions.
