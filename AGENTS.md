# AGENTS.md — BloodRail

Operating instructions for AI coding agents working in [CasperHK/BloodRail](https://github.com/CasperHK/BloodRail), an opinionated, Laravel-inspired web framework for [Blood](https://github.com/anomalyco/blood) (`anomalyco/blood`).

## Core Principles

- **Craft with care:** Treat the framework as a cohesive work of craftsmanship. Favor elegant, understandable interfaces, thoughtful details, and a polished developer experience without sacrificing correctness or simplicity.
- **Explicit over magic:** No string-keyed service containers, reflection-based facades, implicit directory auto-discovery, or hidden global state.
- **Co-located modules:** Keep resource code together under `src/modules/<resource>/` (`model.blood`, `service.blood`, `routes.blood`, `test.blood`).
- **Compiler-enforced boundaries:** Declare all I/O and capabilities via Blood's `needs { ... }` effect system. Keep handlers/controllers thin and push side effects into explicit service/repository layers.
- **Fast feedback loops:** Prefer incremental checks and zero-port loopback tests before touching sockets or external services.

## Repository Layout

```text
.
├── AGENTS.md
├── README.md
├── package.blood
├── src/
│   ├── main.blood               # Entrypoint, router registration, middleware order
│   ├── config/                  # Typed config structs (no env lookups inside modules)
│   ├── migrations/              # Ordered SQL / schema migrations
│   └── modules/
│       └── <resource>/
│           ├── model.blood      # Structs + @derive(sql.Row, std.Json, Eq, Show)
│           ├── service.blood    # Business logic with explicit needs { ... }
│           ├── routes.blood     # @derive(http.Api) endpoints & validation
│           └── test.blood       # Loopback integration + property tests
└── tools/
    └── bloodrail-cli/           # Scaffolder & JSON diagnostic wrapper
```

## Commands & Verification Gate

Run these from the repo root after edits:

```bash
blood check
blood test
```

If you add or modify CLI scaffolding, also verify `tools/bloodrail-cli/` produces deterministic output and updates `src/main.blood` explicitly.

## Coding Conventions

1. **Models & Serialization:** Annotate database/API structs explicitly with `@derive(sql.Row, std.Json, Eq, Show)` (or the minimal subset needed). Never hand-roll ad-hoc JSON maps for core entities.
2. **Routes & Contracts:** Define endpoints using `@derive(http.Api)` in `routes.blood`. Register new route groups explicitly in `src/main.blood`.
3. **Effects & Dependencies:** Pass config and capability layers through explicit parameters or `provide { ... }` blocks—do not introduce mutable globals.
4. **Database Access:** Use parameterized queries via `sql`, `bsqlite`, or `pg`. Never interpolate untrusted strings into SQL.
5. **Error Envelopes:** Return consistent typed error responses; do not swallow errors silently.

## Testing Rules

- **Unit & Integration:** Use `provide { ... }` with `sql.sqlite.Memory` and `http.Call.Loopback` so tests run without binding network ports.
- **Properties & Invariants:** Add property tests (`std.Tape`) for pagination bounds, ID parsing, and authz/validation edge cases.
- **Scope:** Keep changes focused on the requested module; do not refactor unrelated modules in the same PR.

## Safety & Pre-Alpha Caveats

- Blood is pre-1.0 (`v0.0.26`+) with breaking changes, ownership-checker caveats, and unaudited crypto/TLS.
- Never hardcode secrets, tokens, or credentials. Flag any auth, session, or cryptography changes for manual security review.
