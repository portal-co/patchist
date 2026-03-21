# patchist

OSS patching utilities for opsec tooling, in the vein of [Pixie](https://px.dev/).

**Status: Early scaffold. No crates or packages have been implemented yet.**

## What this is

`patchist` is intended to be a collection of patching utilities aimed at operational security (opsec) use cases, similar in spirit to Pixie (an open-source eBPF-based observability tool). The exact scope and design are not yet established in code.

## Repository layout

The project is set up as a dual Rust/Node.js monorepo:

- `crates/` — Rust crates (Cargo workspace members). Currently empty.
- `packages/` — Node.js packages (npm workspace members). Currently empty.
- `Cargo.toml` — Cargo workspace root. Workspace `members` list is empty.
- `package.json` — npm workspace root (`@portal-solutions/patchist`). Workspaces list is empty.

## Tech stack

- **Rust** — primary language for crates; workspace resolver v2 configured.
- **Node.js** — ESM (`"type": "module"`); uses `zshy` as a dev dependency.
- **GitHub**: [portal-co/patchist](https://github.com/portal-co/patchist)

## Current state

The repository was created with an initial scaffold commit. There is no library or binary code yet. The `crates/` and `packages/` directories contain only git-tracking placeholder files.

## Contributing

The project has no contribution guidelines or CI configuration yet. Check back as the codebase develops.
