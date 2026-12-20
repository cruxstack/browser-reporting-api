# browser-reporting-api

A small, self-hosted HTTP service that collects the reports browsers send with
the [Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API),
including Content Security Policy violations, and writes each one to stdout as
a JSON line for your log pipeline.

## Features

- Accepts Reporting API batches and legacy `report-uri` CSP reports at one URL.
- Keeps every report type: CSP, deprecation, intervention, COEP and more.
- Writes accepted reports to stdout and its own logs to stderr, both as JSON.
- Limits CORS to the origins you allow, with wildcards.
- Checks each entry on its own, so one bad entry doesn't cost its whole batch.
- Runs as one static binary or container, configured by environment variables.

## How it works

Point a page's reporting headers at the service:

```http
Reporting-Endpoints: default="https://reports.example.com/v1/reports"
Content-Security-Policy: script-src 'self'; report-to default; report-uri https://reports.example.com/v1/reports
```

Browsers `POST` their reports to `/v1/reports` as `application/reports+json`
or `application/csp-report`. The service checks size, content type and each
entry, then writes every accepted report to stdout as one line:

```json
{"time":"2026-11-06T12:30:00.123456789Z","level":"INFO","msg":"accepted report","received_at":"2026-11-06T12:30:00.123Z","age":1,"type":"csp-violation","url":"https://app.example.com/checkout","user_agent":"Mozilla/5.0 ...","body":{"effectiveDirective":"script-src-elem","blockedURL":"https://cdn.example.net/x.js","disposition":"enforce"}}
```

Collected CSP reports help with the client-side script monitoring that PCI DSS
requirements 6.4.3 and 11.6.1 ask of payment pages; see the
[PCI Security Standards Council's guidance](https://blog.pcisecuritystandards.org/new-information-supplement-payment-page-security-and-preventing-e-skimming).

## Usage

Browsers send reports only to HTTPS endpoints, so put the service behind a
proxy or load balancer that terminates TLS.

```sh
docker build -t browser-reporting-api .
docker run --rm -p 8080:8080 \
  -e APP_REPORTS_ALLOWED_ORIGINS=https://app.example.com \
  browser-reporting-api
```

Or download `browser-reporting-api_linux_amd64.tar.gz` (or `arm64`) from the
[latest release](https://github.com/cruxstack/browser-reporting-api/releases/latest)
and run the binary.

## Configuration

Settings are environment variables, checked at startup: any invalid value
stops the service, with an error that lists every problem.

| Variable                      | Description                                                    | Default   |
| ----------------------------- | -------------------------------------------------------------- | --------- |
| `APP_LISTEN_ADDR`             | TCP address to listen on, `host:port` or `:port`               | `:8080`   |
| `APP_BASE_PATH`               | Path every route is mounted under, such as `/collector`        | `/`       |
| `APP_LOG_LEVEL`               | `debug`, `info`, `warn` or `error`                             | `info`    |
| `APP_MAX_BODY_BYTES`          | Largest request body, in bytes; larger requests get a 413      | `1048576` |
| `APP_REPORTS_ALLOWED_ORIGINS` | Comma-separated origins browsers may send from, or `*` for any | `*`       |

Origins may use a `*` for a whole host label or the port, such as
`https://*.example.com` or `http://localhost:*`. The allowed origins are a CORS
policy, not authentication: treat every report as untrusted input.

## Endpoints

| Endpoint                 | Description                         |
| ------------------------ | ----------------------------------- |
| `POST /v1/reports`       | Receives reports in either format   |
| `GET /v1/manage/healthz` | Health check, `200 {"status":"ok"}` |
| `GET /v1/manage/readyz`  | Readiness, `200 {"status":"ready"}` |

All are under `APP_BASE_PATH`.

## Documentation

| Document                                   | Covers                                                            |
| ------------------------------------------ | ----------------------------------------------------------------- |
| [Reports](docs/reports.md)                 | Browser setup, the endpoint, the accepted formats, the output     |
| [Configuration](docs/configuration.md)     | Environment variables, logs, health checks, running in production |
| [Architecture](docs/architecture.md)       | Packages, the request flow, failure handling, extending it        |
| [Upgrading to v2](docs/upgrading-to-v2.md) | Breaking changes from v1                                          |

## Development

You need Go (the version in `go.mod`) and `make`, plus Docker for the demo. A
[dev container](.devcontainer/devcontainer.json) is included. Linters and the
vulnerability checker run with `go run` at pinned versions, and every test runs
offline.

```sh
make check      # lint, tests and vulnerability check, as CI runs them
make test-e2e   # end-to-end tests through the real wiring
make run        # run the server locally
make report     # send the example reports to it
make demo       # run it in Docker Compose, send the examples, print the output
make down       # stop Docker Compose
make help       # every target
```

`make demo` reads settings from `.env`; copy `.env.example` to change them.
A new example payload in `examples/reports` needs an end-to-end test in `e2e`
that sends it.

- Configuration is read only in `internal/config`, and dependencies are built
  only in `internal/app`.
- A new environment variable has the `APP_` prefix, is checked at startup and
  is documented in `docs/configuration.md`.
- stdout carries only accepted reports; logs go to stderr through `slog`.
- Pull request titles follow Conventional Commits. Each merge to `main` is
  tagged and released, and a breaking change needs an upgrade guide in `docs/`.

## License

Apache-2.0. See [LICENSE](LICENSE).
