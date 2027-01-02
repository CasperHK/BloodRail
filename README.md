# BloodRail

An opinionated, AI-native, Laravel-inspired web framework for [Blood](https://github.com/anomalyco/blood) (`anomalyco/blood`). Built for fast single-binary monoliths, explicit contracts, and tight agent feedback loops—without PHP-style reflection magic or dynamic service containers.

![](./assets/readme-banner.webp)

> **Status: Early Pre-Alpha / Experimental.** The HTTP foundation is available; most framework features remain planned. Blood is pre-1.0 with breaking changes, known ownership-checker gaps, and unaudited crypto/TLS. Do not use for production auth, payments, or high-security workloads yet.

## Why BloodRail?

AI coding agents move fastest when architecture is **explicit, co-located, and compiler-enforced**:

- **Single-source contracts:** Derive HTTP APIs, schemas, and clients via `@derive(http.Api)` and database rows via `@derive(sql.Row)` / `std.Json`.
- **Effect-enforced layers:** Leverage Blood's `needs { ... }` capabilities so controllers stay pure while I/O (`std.sys.Fs`, clocks, network) lives in explicit service/repository layers.
- **Zero-port loopback tests:** Test handlers, auth, and DB queries in milliseconds using `provide { ... }`, `sql.sqlite.Memory`, and `http.Call.Loopback`.
- **Agent-first CLI:** Deterministic scaffolding (`bloodrail make ...`) plus machine-readable diagnostics and a repo-local `AGENTS.md`.
- **Coexists with `blood-web`:** Use BloodRail for convention-heavy CRUD/API monoliths; hand off rich client/islands/WASM surfaces to [blood-web](https://github.com/anomalyco/blood-web) when needed.

## Project Layout

The health module is registered explicitly in `src/main.blood`. Configuration, migrations, and the scaffolder CLI remain unimplemented.

```text
.
├── AGENTS.md                  # Conventions, naming rules, and CLI contracts for agents
├── package.blood              # Blood package manifest
├── src/
│   ├── main.blood             # Entrypoint and explicit route registration
│   ├── config/                # Reserved for typed configuration
│   ├── migrations/            # Reserved for ordered SQL / schema migrations
│   └── modules/
│       └── health/
│           ├── model.blood    # Typed JSON response
│           ├── service.blood  # Health status
│           ├── routes.blood   # Derived HTTP route group
│           └── test.blood     # Socket-free routing tests
└── tools/
    └── bloodrail-cli/         # Reserved for scaffolder & JSON diagnostic wrapper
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

## Planned MVP (v0.1)

- [ ] **Scaffolder CLI:** `make resource`, `make migration`, `check:json` updating an explicit router registry.
- [ ] **Data layer:** Typed query helpers and migration runner over [sql](https://github.com/anomalyco/blood/blob/dev/pkg/sql), [bsqlite](https://github.com/anomalyco/blood/blob/dev/pkg/bsqlite), and [pg](https://github.com/anomalyco/blood/blob/dev/pkg/pg).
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
