# Contributing to Argus

Argus is a collection of independent security-defense projects under one
organization name. Each project lives in its own directory and its own git
repository.

## Project conventions

Every `argus/<project>/` follows this layout: **one directory per language**,
all isolated, all sharing one `spec/` with conformance vectors.

```
<project>/
├── README.md            # what it does, what it does NOT stop, how to run
├── LICENSE              # Apache-2.0 by default
├── .gitignore
├── Makefile             # `make conformance` runs every installed language port
├── spec/                # language-neutral semantics + vectors (JSON + CSV for no-dep ports)
├── node/                # Node/TypeScript reference implementation
├── python/  go/  rust/  php/  ruby/  cpp/  java/  zig/   # one dir per port
└── web/  android/  ios/   # frontends, when the domain needs them
```

Each language directory is **self-contained** (its own `package.json` /
`Cargo.toml` / `go.mod` / `composer.json` / `*.gemspec` / `CMakeLists.txt`). No
cross-language imports. The only shared contract is `spec/`.

Storage is **always pluggable**: each port defines a `Store` interface + an
in-memory default, and lets the caller inject Redis/DB/custom. Never hard-wire a
backend.

### Required in every project README

- **Threat model** (what it defends, what it explicitly does *not*).
- **Layout** (the per-language tree above).
- **Quick start** (one command to run) + **Conformance** (`make conformance`).

### Repository granularity

- One git repo per project (`argus/captcha/.git`, `argus/waf/.git`, …).
- Each language *directory* lives in that project repo (not a separate repo).
- Do **not** make the org root a monorepo. The root holds docs, the index, and brand assets.
- Version and release each project independently.

## Security rules

- **Never commit secrets.** CI runs a secret scanner; use `${ENV}` expansion.
- **Fail closed.** On ambiguity, deny.
- **Constant-time** comparisons for anything secret-derived.
- **No secret in logs.** Redact tokens, keys, passwords.
- **Document limits.** If it isn't a cryptographic boundary, say so.

## Adding a new defense category

1. `mkdir argus/<name>` and `git init` inside it.
2. Copy the scaffold: `LICENSE`, `.gitignore`, `README.md` from an existing project.
3. Write the README threat-model section *first* — decide what it does and doesn't stop.
4. Add a `spec/` with test vectors so language ports stay compatible.
5. Add the project to the table in the org root [`README.md`](../README.md).
