# Catalogue des Règles (`GF000`–`GF082`)

> [English](Rule-Catalog) | **Français**

| Règle | Domaine / Portée | Description | Seuil par défaut |
| :--- | :--- | :--- | :--- |
| `GF000` | Fichier | Erreur de syntaxe CST (`Tree-sitter` `ERROR` / `MISSING`, `Dockerfile` ou dictionnaire `i18n`) | `0` |
| `GF001` | `Code` / `Scripts` | Nombre maximal de lignes par fichier source ou script | `<= 250` |
| `GF002` | Fonction | Nombre maximal de lignes effectives par fonction / méthode / closure | `<= 50` |
| `GF003` | Fonction | Nombre maximal de paramètres par signature (hors `self` / `cls`) | `<= 4` |
| `GF004` | Fonction | Complexité cognitive maximale (avec pénalité d'imbrication) | `<= 10` |
| `GF005` | Fonction | Complexité cyclomatique `McCabe` maximale | `<= 10` |
| `GF006` | Fonction | Profondeur maximale d'imbrication de flux de contrôle | `<= 4` |
| `GF007` | Fichier | Couplage sortant maximal (`imports` / `use` par fichier) | `<= 15` |
| `GF008` | Type | Nombre maximal de méthodes par `struct` / `impl` / `trait` / `class` | `<= 10` |
| `GF010` | Fichier | Constructions interdites (`unsafe`, `unwrap`, `expect`, `panic!`, `todo!`, `dbg!`) | `0` |
| `GF020` | Workspace | Duplication structurelle d'AST Type-2 (empreinte `BLAKE3` 128 bits normalisée `$ID`/`$LIT`) | `>= 15` lignes & `>= 40` nœuds |
| `GF021` | `Code` | Export public mort (`pub` / `export` / symbole Python public non référencé hors points d'entrée) | `0` |
| `GF030` | Docker | Image de base `FROM` non épinglée ou utilisant `:latest` | `0` |
| `GF031` | Docker | Stage final s'exécutant sous `root` (absence de `USER` non-privilégié) | `0` |
| `GF032` | Docker | Danger de sécurité (`sudo` dans `RUN`, `ADD` local non-archive, secret dans `ENV`/`ARG`) | `0` |
| `GF033` | Docker | Hygiène de layer (`WORKDIR` relatif, cache `apt`/`pip` non purgé) | `0` |
| `GF034` | Docker | Absence ou incohérence de `.dockerignore` vis-à-vis des langages détectés | `0` |
| `GF040` | Fichier | Détection native zéro dépendance de secrets / clés privées PEM (valeur systématiquement masquée) | `0` |
| `GF041` | Scanner | Secret détecté par `gitleaks` (ingestion `SARIF` 2.1.0 unifiée) | `0` |
| `GF042` | Scanner | Vulnérabilité dépendance détectée par `osv-scanner` (ingestion `SARIF` 2.1.0 unifiée) | `0` |
| `GF043` | Scanner | Binaire externe requis (`gitleaks` / `osv-scanner`) introuvable dans `PATH` (`required` / `--strict-tools`) | `0` |
| `GF050` | Workspace | Couverture de lignes `LCOV` (`lcov.info`) inférieure au seuil minimal exigé | `min_line_coverage` (`85 %`) |
| `GF052` | Workspace | Score de mutation (`cargo-mutants`, `Stryker`, `mutmut`, `gremlins`, `PITest`, `Stryker.NET`, `Infection`, `mutation_test`) inférieur au seuil minimal exigé ou rapport vide | `min_mutation_score` (`100 %`) |
| `GF060` | `Code` vs `Forme` | Feuille `.css`/`.scss` hors `Forme`, ou fuite CSS-in-JS / `style=` / `#hex` / unité CSS dans `Code` | `0` |
| `GF061` | `Forme` | Couleur brute, `px` magique ou `!important` hors `tokens/`, ou fuite `content: "Texte"` / `url(data:)` | `0` |
| `GF062` | `Texte` / `i18n` | HTML dans `Texte`, asymétrie de clés entre langues, clé `t("...")` manquante/morte, ou texte JSX hors `t()` | `0` |
| `GF063` | `Contenus` | HTML brut hors code fencé/inline, logique/style MDX interdit, saut de titres, image sans `alt`, ou `.md` égaré | `0` |
| `GF064` | `Asset` | Asset hors `assets/`, `> max_asset_bytes`, SVG dangereux (`<script>`/`on*=`), `<svg>`/`data:` inline, lien cassé ou orphelin | `0` |
| `GF065` | `Scripts` | Import de `Scripts` depuis `Code`, ou script dans `scripts/`/`tools/` dépourvu de couverture de test | `0` |
| `GF066` | `Code` (`a11y`) | `<div/span/p onClick>` sans rôle clavier, `<img>` sans `alt`, `<button>` sans `type` ou sans label accessible | `0` |
| `GF070` | Gouvernance & Intégrité | Bypass linter (`eslint-disable`, `@ts-ignore`, `#[allow]`), `garde.lock` altéré ou dérive du bloc géré `AGENTS.md` / `.agents/skills/` (`garde sync`) | `0` |
| `GF071` | Architecture | Cycle de dépendances inter-fichiers détecté par l'algorithme SCC de Tarjan (`#![no_std]`) | `0` cycle |
| `GF072` | Architecture | Violation des frontières déclaratives `[[boundaries]]` ou de la hiérarchie Atomic Design (`atoms -> molecules -> organisms`) | `0` |
| `GF073` | KISS | Ternaire imbriqué, train d'accès de propriétés violant la Loi de Déméter (`a.b.c.d.e`), tuple anonyme dépassant `max_tuple_arity` ou dépaquetage de tuple global dangereux (Rust, Python, TS/JS, C#, Dart) | `0` ternaire imbriqué / `<= 4` segments / `<= 2` arité tuple / `0` dépaquetage global |
| `GF074` | YAGNI (local) | Barrel file `export *` / wildcard import, excès de drapeaux booléens ou marqueur `TODO`/`FIXME`/`HACK` dans `Code` | `<= 1` paramètre `bool` |
| `GF075` | YAGNI (global) | Contrat comportemental (`trait` / `interface` / `Protocol` avec méthodes) hors `entrypoints` ayant `<= 1` implémentation | `>= 2` implémentations |
| `GF076` | Forteresse TDD | Test sans assertion réelle, assertion tautologique (`assert!(true)`), ou absence de test/`stories` compagnon (`1:1`) | `>= 1` vraie assertion |
| `GF077` | Git Hygiene | Message de commit non conforme aux Conventional Commits (`<type>(<scope>): <description>`) ou résumé vague (`wip`, `misc`) | `<= 100` caractères |
| `GF080` | Langage AST (Tier 1) | Idiomes & sécurité AST natifs sans outil externe sur les 23 langages supportés | `0` |
| `GF081` | Configs Outils (Tier 2) | Affaiblissement de configurations d'outils (`pyproject.toml`, `ruff.toml`, `tsconfig.json`, `mutants.toml`, `stryker*.json`, `infection.json5`, `.hadolint.yaml`, `.shellcheckrc`, `phpstan.neon`, etc.) | `0` |
| `GF082` | Outils Écosystème (Tier 3) | Diagnostic ingéré depuis les vérificateurs externes (`ruff`, `mypy`, `oxlint`, `tsc`, `shellcheck`, `hadolint`, `yamllint`, `phpstan`, `dart analyze`, `golangci-lint`, etc.) | `0` |
