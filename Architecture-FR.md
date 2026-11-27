# Architecture Interne

> [English](Architecture) | **Français**

Garde-fou applique strictement le modèle **Functional Core, Imperative Shell**, vérifié à la compilation et par `tests/architecture.rs` :

| Crate | Environnement | Rôle | E/S disque/env/process | Sortie console |
| :--- | :--- | :--- | :--- | :--- |
| `gf-core` | `#![no_std]` + `alloc` | Modèle algébrique pur (`Span`, `RepoPath`, `DomainKind`, `BoundaryRule`, `CommitConfig`, `ToolsConfig`, `UastDocument`, `Validation`) | Interdit | Interdit |
| `gf-rules` | `#![no_std]` + `alloc` | Moteur de règles locales et globales (`GF020`/`GF021`), Tarjan DAG (`GF071`), `[[boundaries]]` (`GF072`), KISS/YAGNI/TDD (`GF073`–`GF076`), écosystème (`GF080`–`GF082`) | Interdit | Interdit |
| `gf-parsers` | `std` pur (0 I/O) | Extracteurs `Tree-sitter` & analyseurs Rust sûr pour les 23 `LanguageId` + formats spécialisés (`GF080`/`GF081`) | Interdit | Interdit |
| `gf-engine` | Shell impératif | Cache `BLAKE3` `.garde-fou-cache/v22/`, `garde sync` (`AGENTS.md` + `skills.sh`), `garde.lock`, `garde init`, adaptateurs d'outils (`GF082`), orchestration `SARIF` | Autorisé | Interdit |
| `gf-cli` | Binaire `garde` | Sous-commandes `check`, `tui`, `init`, `config`, `cache`, `sync`, `lock`, `commit-msg`, `uninstall`, TUI pur Rust (`ui/`, `tui/`) et formateurs (`human`, `agent`, `sarif` 2.1.0) | Autorisé | `src/output.rs` uniquement |
