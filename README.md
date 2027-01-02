# BloodRail

An opinionated, AI-native, Laravel-inspired web framework for [Blood](https://github.com/anomalyco/blood) (`anomalyco/blood`). Built for fast single-binary monoliths, explicit contracts, and tight agent feedback loops—without PHP-style reflection magic or dynamic service containers.

![](./assets/readme-banner.webp)

> **Status: Early Pre-Alpha / Experimental.** The HTTP and database foundations are available; most framework features remain planned. Blood is pre-1.0 with breaking changes, known ownership-checker gaps, and unaudited crypto/TLS implementations. Do not use for production auth, payments, or high-security workloads yet.

## Why BloodRail?

AI coding agents move fastest when architecture is **explicit, co-located, and compiler-enforced**:

- **Single-source contracts:** Derive HTTP APIs, schemas, and clients via `@derive(http.Api)` and database rows via `@derive(sql.Row)` / `std.Json`.
- **Effect-enforced layers:** Leverage Blood's `needs { ... }` capabilities so controllers stay pure while I/O (`std.sys.Fs`, clocks, network) lives in explicit service/repository layers.
- **Zero-port loopback tests:** Test handlers, auth, and DB queries in milliseconds using `provide { ... }`, `sql.sqlite.Memory`, and `http.Call.Loopback`.
- **Agent-first CLI:** Deterministic scaffolding (`bloodrail make ...`) plus machine-readable diagnostics and a repo-local `AGENTS.md`.
- **Coexists with `blood-web`:** Use BloodRail for convention-heavy CRUD/API monoliths; hand off rich client/islands/WASM surfaces to [blood-web](https://github.com/anomalyco/blood-web) when needed.

## Project Layout

The health and example notes modules are registered explicitly in `src/main.blood`. The CLI has a command-line skeleton; scaffolding and diagnostics remain unimplemented.

```text
.
├── AGENTS.md                  # Conventions, naming rules, and CLI contracts for agents
├── package.blood              # Blood package manifest
├── src/
│   ├── main.blood             # Entrypoint and explicit route registration
│   ├── postgres.blood         # PostgreSQL entrypoint
│   ├── config/                # PostgreSQL connection policy
│   ├── migrations/            # Explicit, ordered migration registry
│   └── modules/
│       ├── health/            # Liveness endpoint
│       └── notes/             # Example model, service, routes, and tests
└── tools/
    └── bloodrail-cli/         # Standalone CLI package
```

## Quick Start

```bash
# Install Blood using the instructions in https://github.com/anomalyco/blood.
# This skeleton was created against Blood 0.0.30.
blood check
blood test
blood run
```

The server listens on `127.0.0.1:8080`. `GET /` returns a welcome page. `GET /health` returns `{"status":"ok"}` as JSON. This is a liveness response only; it does not check external dependencies. Unknown paths return 404 and unsupported methods return 405.

Native tests and `blood run` require a supported Clang toolchain; on Windows, they also require the MSVC build tools and Windows SDK. The HTTP tests run without binding a port but require native execution.

## Database and example notes

The default entrypoint creates `bloodrail.sqlite3` in the working directory and applies the explicitly registered migrations before starting the server. SQLite uses the upstream adapter's WAL and `synchronous=NORMAL` defaults; see [sql.sqlite](https://github.com/anomalyco/blood/tree/v0.0.30/pkg/sql/sqlite) for durability considerations.

The experimental notes API is unauthenticated and is intended only as an example:

```bash
curl -X POST http://127.0.0.1:8080/notes \
  -H 'Content-Type: application/json' \
  -d '{"id":1,"body":"Hello BloodRail"}'
curl http://127.0.0.1:8080/notes
```

Clients supply a positive integer ID and nonblank body. Duplicate IDs return 409; invalid notes return 400.

For PostgreSQL, supply `DATABASE_URL` through your environment or secret manager, then run:

```bash
blood run bloodrail.postgres.main
```

The URL must include `sslmode=verify-full` and a DNS hostname matching the server certificate. The PostgreSQL entrypoint uses AWS-LC-backed crypto and TLS providers and system trust roots; their native dependencies require FFI. This integration is experimental and needs manual security review. Both backends use the same `sql.Db` repository and migration registry. The PostgreSQL connection path requires a compatible external server and is not covered by the default in-memory SQLite tests.

Migrations are forward-only, checksum-verified, and applied transactionally one version at a time. Run only one migrator at a time. Startup fails if migration or database initialization fails.

## CLI skeleton

The CLI is a separate Blood package using the built-in `cli.Command` parser:

```bash
cd tools/bloodrail-cli
blood check
blood test
blood run -- --help
```

Help and `--version` work. `make resource <name>`, `make migration <name>`, and `check:json` (also spelled `check-json`) are reserved commands: they report that they are not implemented and exit with code 1 without modifying files. Invalid arguments exit with code 2. JSON diagnostics and automatic router registration are planned, not yet available.

## Planned MVP (v0.1)

- [ ] **Scaffolder CLI:** `make resource`, `make migration`, `check:json` updating an explicit router registry.
- [ ] **Data layer:** Extend the SQL foundation with additional query helpers, database configuration, and PostgreSQL integration tests.
- [ ] **HTTP & contracts:** Standardized error envelopes, request validation, and `@derive(http.Api)` route groups.
- [ ] **Test harness:** Prewired `provide` fixtures for in-memory SQLite, deterministic clocks, and loopback clients.
- [ ] **Observability:** Structured logging, request IDs, and [otel](https://github.com/anomalyco/blood/blob/dev/pkg/otel) / [metrics](https://github.com/anomalyco/blood/blob/dev/pkg/metrics) hooks.
- [ ] **Agent guardrails:** `AGENTS.md` + lint rules blocking hidden globals and reflection-style DI.

## Non-Goals (Anti-Features for AI)

- String-keyed service containers or runtime reflection/facades.
- Implicit directory auto-discovery that hides side effects.
- Microservices-by-default templates.

## References

- [Blood Repository](https://github.com/anomalyco/blood) & [Agent Skills (`skills/blood/`)](https://github.com/anomalyco/blood/tree/dev/skills/blood)
- [blood-web](https://github.com/anomalyco/blood-web)
- Packages: [http](https://github.com/anomalyco/blood/blob/dev/pkg/http), [sql](https://github.com/anomalyco/blood/blob/dev/pkg/sql), [bsqlite](https://github.com/anomalyco/blood/blob/dev/pkg/bsqlite), [pg](https://github.com/anomalyco/blood/blob/dev/pkg/pg), [redis](https://github.com/anomalyco/blood/blob/dev/pkg/redis), [kv](https://github.com/anomalyco/blood/blob/dev/pkg/kv)

## License

MIT (verify compatibility with upstream dependencies before distributing).
