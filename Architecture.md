# Internal Architecture

> **English** | [Français](Architecture-FR)

Garde-fou strictly follows **Functional Core, Imperative Shell**, enforced at compile time and via `tests/architecture.rs`:

| Crate | Environment | Responsibility | Disk/Env/Process I/O | Console Output |
| :--- | :--- | :--- | :--- | :--- |
| `gf-core` | `#![no_std]` + `alloc` | Pure algebraic model (`Span`, `RepoPath`, `DomainKind`, `BoundaryRule`, `CommitConfig`, `ToolsConfig`, `UastDocument`, `Validation`) | Forbidden | Forbidden |
| `gf-rules` | `#![no_std]` + `alloc` | Local & global rule engine (`GF020`/`GF021`), Tarjan DAG (`GF071`), `[[boundaries]]` (`GF072`), KISS/YAGNI/TDD (`GF073`–`GF076`), ecosystem (`GF080`–`GF082`) | Forbidden | Forbidden |
| `gf-parsers` | Pure `std` (0 I/O) | Safe Rust `Tree-sitter` extractors & analyzers for all 23 `LanguageId` + specialized formats (`GF080`/`GF081`) | Forbidden | Forbidden |
| `gf-engine` | Imperative Shell | `BLAKE3` cache `.garde-fou-cache/v22/`, `garde sync` (`AGENTS.md` + `skills.sh`), `garde.lock`, `garde init`, tool adapters (`GF082`), `SARIF` orchestration | Allowed | Forbidden |
| `gf-cli` | `garde` Binary | Subcommands `check`, `tui`, `init`, `config`, `cache`, `sync`, `lock`, `commit-msg`, `uninstall`, pure Rust TUI (`ui/`, `tui/`), and reporters (`human`, `agent`, `sarif` 2.1.0) | Allowed | `src/output.rs` only |
