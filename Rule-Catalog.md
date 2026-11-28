# Rule Catalog (`GF000`–`GF082`)

> **English** | [Français](Catalogue-Regles-FR)

| Rule | Domain / Scope | Description | Default Threshold |
| :--- | :--- | :--- | :--- |
| `GF000` | File | CST syntax error (`Tree-sitter` `ERROR` / `MISSING`, `Dockerfile`, or `i18n` dictionary) | `0` |
| `GF001` | `Code` / `Scripts` | Maximum lines per source file or script | `<= 250` |
| `GF002` | Function | Maximum effective lines per function / method / closure | `<= 50` |
| `GF003` | Function | Maximum parameters per signature (excluding `self` / `cls`) | `<= 4` |
| `GF004` | Function | Maximum cognitive complexity (with nesting penalty) | `<= 10` |
| `GF005` | Function | Maximum McCabe cyclomatic complexity | `<= 10` |
| `GF006` | Function | Maximum control-flow nesting depth | `<= 4` |
| `GF007` | File | Maximum outgoing coupling (`imports` / `use` per file) | `<= 15` |
| `GF008` | Type | Maximum methods per `struct` / `impl` / `trait` / `class` | `<= 10` |
| `GF010` | File | Forbidden constructs (`unsafe`, `unwrap`, `expect`, `panic!`, `todo!`, `dbg!`) | `0` |
| `GF020` | Workspace | Type-2 structural AST duplication (normalized `$ID`/`$LIT` 128-bit `BLAKE3` hash) | `>= 15` lines & `>= 40` nodes |
| `GF021` | `Code` | Dead public export (`pub` / `export` / public Python symbol unreferenced outside entrypoints) | `0` |
| `GF030` | Docker | Unpinned `FROM` base image or `:latest` tag | `0` |
| `GF031` | Docker | Final stage running as `root` (missing non-privileged `USER`) | `0` |
| `GF032` | Docker | Security hazard (`sudo` in `RUN`, local non-archive `ADD`, secret in `ENV`/`ARG`) | `0` |
| `GF033` | Docker | Layer hygiene (relative `WORKDIR`, unpurged `apt`/`pip` cache) | `0` |
| `GF034` | Docker | Missing or inconsistent `.dockerignore` for detected languages | `0` |
| `GF040` | File | Native zero-dependency secret / PEM private key detection (values always masked) | `0` |
| `GF041` | Scanner | Secret detected by `gitleaks` (unified `SARIF` 2.1.0 ingestion) | `0` |
| `GF042` | Scanner | Dependency vulnerability detected by `osv-scanner` (unified `SARIF` 2.1.0 ingestion) | `0` |
| `GF043` | Scanner | Required external binary (`gitleaks` / `osv-scanner`) missing from `PATH` (`required` / `--strict-tools`) | `0` |
| `GF050` | Workspace | `LCOV` line coverage (`lcov.info`) below required minimum threshold | `min_line_coverage` (`85%`) |
| `GF052` | Workspace | Mutation testing score (`cargo-mutants`, `Stryker`, `mutmut`, `gremlins`, `PITest`, `Stryker.NET`, `Infection`, `mutation_test`) below minimum threshold or vacuous report | `min_mutation_score` (`100%`) |
| `GF060` | `Code` vs `Forme` | `.css`/`.scss` outside `Forme`, or CSS-in-JS / `style=` / `#hex` / CSS unit leak inside `Code` | `0` |
| `GF061` | `Forme` | Raw color, magic `px`, or `!important` outside `tokens/`, or `content: "Text"` / `url(data:)` leak | `0` |
| `GF062` | `Texte` / `i18n` | HTML in `Texte`, cross-locale key asymmetry, missing/dead `t("...")` key, or hardcoded JSX text | `0` |
| `GF063` | `Contenus` | Raw HTML outside fenced/inline code, forbidden MDX logic/styles, heading skip, image without `alt`, or stray `.md` | `0` |
| `GF064` | `Asset` | Asset outside `assets/`, `> max_asset_bytes`, unsafe SVG (`<script>`/`on*=`), inline `<svg>`/`data:`, broken link, or orphan | `0` |
| `GF065` | `Scripts` | Importing `Scripts` from `Code`, or script under `scripts/`/`tools/` lacking automated test coverage | `0` |
| `GF066` | `Code` (`a11y`) | `<div/span/p onClick>` without keyboard role, `<img>` without `alt`, `<button>` without `type` or accessible label | `0` |
| `GF070` | Governance & Integrity | Linter bypass (`eslint-disable`, `@ts-ignore`, `#[allow]`), tampered `garde.lock`, or `AGENTS.md`/`.agents/skills/` drift (`garde sync`) | `0` |
| `GF071` | Architecture | Inter-file dependency cycle detected via `#![no_std]` Tarjan SCC | `0` cycles |
| `GF072` | Architecture | Declarative `[[boundaries]]` violation or Atomic Design hierarchy breach (`atoms -> molecules -> organisms`) | `0` |
| `GF073` | KISS | Nested ternary, Law of Demeter property chain (`a.b.c.d.e`), anonymous tuple exceeding `max_tuple_arity`, or unsafe module/global tuple unpacking (Rust, Python, TS/JS, C#, Dart) | `0` nested ternaries / `<= 4` segments / `<= 2` tuple arity / `0` global unpacks |
| `GF074` | YAGNI (local) | Barrel `export *` / wildcard import, excessive boolean flags, or `TODO`/`FIXME`/`HACK` marker in `Code` | `<= 1` `bool` param |
| `GF075` | YAGNI (global) | Behavioral contract (`trait` / `interface` / `Protocol` with methods) outside `entrypoints` having `<= 1` implementation | `>= 2` implementations |
| `GF076` | TDD Fortress | Assertion-free test, tautological assertion (`assert!(true)`), or missing `1:1` companion test/`.stories` | `>= 1` real assertion |
| `GF077` | Git Hygiene | Commit message violating Conventional Commits (`<type>(<scope>): <description>`) or vague summary (`wip`, `misc`) | `<= 100` chars |
| `GF080` | Language AST (Tier 1) | Native zero-dependency AST idioms & security checks across all 23 supported languages | `0` |
| `GF081` | Tool Configs (Tier 2) | Anti-weakening audit of tool configs (`pyproject.toml`, `ruff.toml`, `tsconfig.json`, `mutants.toml`, `stryker*.json`, `infection.json5`, `.hadolint.yaml`, `.shellcheckrc`, `phpstan.neon`, etc.) | `0` |
| `GF082` | Ecosystem Tools (Tier 3) | Unified diagnostics ingested from external verifiers (`ruff`, `mypy`, `oxlint`, `tsc`, `shellcheck`, `hadolint`, `yamllint`, `phpstan`, `dart analyze`, `golangci-lint`, etc.) | `0` |
