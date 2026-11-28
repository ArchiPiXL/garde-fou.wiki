# Langages, Fonctionnalités & Frameworks Supportés

> [English](Supported-Stack) | **Français**

## Langages & Formats Analysés (23 `LanguageId` + formats spécialisés)

| Catégorie | Langages / Formats | Slugs (`--lang` / `garde-fou.toml`) |
| :--- | :--- | :--- |
| **Systèmes & Backend** | Rust (Edition 2024), Go, Kotlin / JVM, C# / .NET, PHP 8.4, Python | `rust`, `go`, `kotlin`, `csharp`, `php`, `python` |
| **Web, UI & Mobile** | TypeScript / JavaScript (`TS`/`TSX`/`JS`/`JSX`), Astro, HTML5, CSS / SCSS, Twig 3, Dart 3.6+ / Flutter 3.x | `typescript`, `astro`, `html`, `css`, `twig`, `dart` |
| **Bases de Données** | SQL multi-dialectes (`PostgreSQL`, `MariaDB`, `SQLite`), Oracle PL/SQL | `sql`, `plsql` |
| **Automatisation & Infra** | POSIX Shell / Bash, PowerShell, `Dockerfile` / `Containerfile`, YAML 1.2 (Compose & GitHub Actions), TOML, XML / SVG | `shell`, `powershell`, `yaml`, `toml`, `xml` |
| **Contenus, Savoir & Diagrammes** | Markdown / GFM / MDX, Jupyter (`.ipynb`), Quarto (`.qmd`), Obsidian Canvas (`.canvas`), Mermaid v11, PlantUML | `markdown`, `mermaid`, `plantuml` |
| **Localisation & Modding** | JSON / JSONC, GNU Gettext (`.po`/`.pot`), Project Fluent (`.ftl`), ARB / XLIFF, Minecraft 1.21+ `.mcfunction` | `mcfunction` |

## Fonctionnalités Transversales (`features`)

| Feature (`--feature`) | Capacités & Garde-fous |
| :--- | :--- |
| `docker` | Sécurité `Dockerfile` / `Containerfile` (`GF030`–`GF034`), `.dockerignore`, bridges AST `RUN` |
| `git-hooks` | Hooks Git `lefthook` (`pre-commit`, `commit-msg` Conventional Commits `GF077`, `pre-push`) |
| `ci-github` | Durcissement GitHub Actions (`permissions`, pinning SHA/tag, anti-injection, `actionlint`/`zizmor`) |
| `task-runner` | Intégration `Taskfile.yml`, `justfile` et verrouillage reproductible `mise.toml` |
| `ui` | Ségrégation `Code`/`Forme`, Design Tokens (`GF060`–`GF061`) et accessibilité statique `a11y` (`GF066`) |
| `i18n` | Dictionnaires `Texte` symétriques sans HTML (`GF062`), ICU / Gettext / Fluent / ARB / XLIFF |
| `content` | Pureté éditoriale Markdown / MDX (`GF063`), frontmatter YAML 1.2, hiérarchie de titres et ancres |
| `tdd` | Forteresse TDD (`GF076`) : couverture `LCOV` (`GF050`), mutations (`GF052`), parité tests `1:1` |
| `storybook` | Parité obligatoire `.stories.tsx` (`GF076`) |
| `panda-css` | Garde-fous Panda CSS zéro-runtime (`panda.config.*`, `styled-system/`) |
| `m3e` | Material Design 3 Expressive (appariement tonal, ressorts Spatial/Effects, cibles `48dp`) |
| `w3c` | Modèles de contenu W3C HTML5, WAI-ARIA 1.2 et conformité WCAG 2.2 AA/AAA |
| `ai-ml` | Gouvernance ML / Deep Learning & Agents LLM (`PyTorch`, `Keras 3`, `LangChain`/`LangGraph`) |
| `diagrams` | Diagrammes-as-Code (`Mermaid` v11 & `PlantUML`) |

## Frameworks & Écosystèmes (`frameworks`)

- **Web, Edge & Node.js** : `react`, `astro`, `nextjs`, `react-router`, `cloudflare-workers`, `drizzle`, `nodejs`, `express`, `mongoose`
- **Python & IA/ML** : `fastapi`, `django`, `nicegui`, `pytorch`, `tensorflow`, `langchain`
- **Backend, Mobile & Bases de Données** : `cargo-workspace`, `symfony`, `doctrine`, `flutter`, `postgresql`, `mariadb`, `docker-compose`
- **Savoir, Académique & Modding** : `obsidian`, `quarto`, `jupyter`, `minecraft-mod`, `kilt`, `datapack`

## Archétypes Proportionnels (`[project] archetype`)

| Archétype | Type de dépôt ciblé |
| :--- | :--- |
| `minimal` | Workspace de gouvernance minimal sans langage imposé |
| `scripts` | Dépôts de scripts d'automatisation / installeurs (`install.sh`, `setup.ps1`, PEP 723 `.py`) |
| `infra` | Stacks d'infrastructure et conteneurs (`compose.yaml`, `Dockerfile`, `stacks/`) |
| `knowledge` | Coffres Obsidian et bases de connaissances Markdown / JSON Canvas |
| `academic` | Dépôts académiques et data-science (Jupyter `.ipynb` & Quarto `.qmd`) |
| `software` | Projets logiciels complets imposant la ségrégation stricte des 6 domaines |


## Stack de Tests de Mutation (`GF052` — Taux de Destruction `100 %` par Défaut)

| Langage | Outil | Commande | Rapport | Configuration Durcie (`GF081`) |
| :--- | :--- | :--- | :--- | :--- |
| `rust` | `cargo-mutants` | `cargo mutants --output mutants.out` | `mutants.out/outcomes.json` | `mutants.toml` |
| `typescript` | `Stryker` | `pnpm exec stryker run` | `reports/mutation/mutation.json` | `stryker.config.json` |
| `python` | `mutmut` | `uv run mutmut run && uv run mutmut results --json > reports/mutation/mutmut.json` | `reports/mutation/mutmut.json` | `pyproject.toml` |
| `go` | `gremlins` | `gremlins unleash --output reports/mutation/gremlins.json` | `reports/mutation/gremlins.json` | `.gremlins.yml` |
| `kotlin` | `PITest` | `./gradlew pitest` | `build/reports/pitest/mutations.xml` | `build.gradle.kts` |
| `csharp` | `Stryker.NET` | `dotnet stryker --reporter json` | `StrykerOutput/reports/mutation-report.json` | `stryker-config.json` |
| `php` | `Infection` | `vendor/bin/infection --logger-stryker=report:reports/mutation/mutation.json` | `reports/mutation/mutation.json` | `infection.json5` |
| `dart` | `mutation_test` | `dart run mutation_test --output reports/mutation` | `reports/mutation/mutation.json` | `pubspec.yaml` |
