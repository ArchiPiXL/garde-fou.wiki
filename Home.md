# Garde-fou Wiki

> **English** | [Français](Accueil-FR)

Welcome to the **Garde-fou (`garde`)** documentation wiki.

Garde-fou is a polyglot static analyzer and architectural governance orchestrator built in Safe Rust (`0 unsafe`, `#![no_std]` rule core, `Tree-sitter` -> `UAST`, `BLAKE3` incremental cache, `SARIF` 2.1.0 & `LCOV`).

## Documentation Index

- **[Supported Stack](Supported-Stack)** — All 23 `LanguageId`, 14 cross-cutting features, 28 frameworks, and 6 proportional archetypes.
- **[Six-Domain Segregation](Six-Domains)** — Hermetic separation across `Code`, `Scripts`, `Forme`, `Texte`, `Contenus`, and `Asset` (`GF060`–`GF066`).
- **[Rule Catalog (`GF000`–`GF082`)](Rule-Catalog)** — Every rule code, domain scope, description, and default threshold.
- **[CLI & Workflows Reference](CLI-Reference)** — Full command reference for `init`, `check`, `tui`, `config`, `cache`, `sync`, `lock`, `commit-msg`, and `uninstall`.
- **[Internal Architecture](Architecture)** — Functional Core / Imperative Shell crate boundaries (`gf-core`, `gf-rules`, `gf-parsers`, `gf-engine`, `gf-cli`).
