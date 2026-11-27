# Wiki Garde-fou

> [English](Home) | **Français**

Bienvenue sur la documentation Wiki de **Garde-fou (`garde`)**.

Garde-fou est un analyseur statique polyglotte et orchestrateur de gouvernance architecturale écrit en Rust sûr (`0 unsafe`, cœur de règles `#![no_std]`, `Tree-sitter` -> `UAST`, cache incrémental `BLAKE3`, `SARIF` 2.1.0 & `LCOV`).

## Index de la Documentation

- **[Stack Supportée](Stack-Supportee-FR)** — Les 23 `LanguageId`, 14 fonctionnalités transversales, 28 frameworks et 6 archétypes proportionnels.
- **[Ségrégation des 6 Domaines](Six-Domaines-FR)** — Séparation hermétique entre `Code`, `Scripts`, `Forme`, `Texte`, `Contenus` et `Asset` (`GF060`–`GF066`).
- **[Catalogue des Règles (`GF000`–`GF082`)](Catalogue-Regles-FR)** — Référence complète des règles, portées et seuils par défaut.
- **[Référence CLI & Workflows](Reference-CLI-FR)** — Guide des sous-commandes `init`, `check`, `tui`, `config`, `cache`, `sync`, `lock`, `commit-msg` et `uninstall`.
- **[Architecture Interne](Architecture-FR)** — Frontières Functional Core / Imperative Shell (`gf-core`, `gf-rules`, `gf-parsers`, `gf-engine`, `gf-cli`).
