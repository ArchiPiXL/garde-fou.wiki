# Supported Languages, Features & Frameworks

> **English** | [Français](Stack-Supportee-FR)

## Analyzed Languages & Formats (23 `LanguageId` + specialized formats)

| Category | Languages / Formats | Slugs (`--lang` / `garde-fou.toml`) |
| :--- | :--- | :--- |
| **Systems & Backend** | Rust (Edition 2024), Go, Kotlin / JVM, C# / .NET, PHP 8.4, Python | `rust`, `go`, `kotlin`, `csharp`, `php`, `python` |
| **Web, UI & Mobile** | TypeScript / JavaScript (`TS`/`TSX`/`JS`/`JSX`), Astro, HTML5, CSS / SCSS, Twig 3, Dart 3.6+ / Flutter 3.x | `typescript`, `astro`, `html`, `css`, `twig`, `dart` |
| **Databases** | Multi-dialect SQL (`PostgreSQL`, `MariaDB`, `SQLite`), Oracle PL/SQL | `sql`, `plsql` |
| **Automation & Infra** | POSIX Shell / Bash, PowerShell, `Dockerfile` / `Containerfile`, YAML 1.2 (Compose & GitHub Actions), TOML, XML / SVG | `shell`, `powershell`, `yaml`, `toml`, `xml` |
| **Content, Knowledge & Diagrams** | Markdown / GFM / MDX, Jupyter (`.ipynb`), Quarto (`.qmd`), Obsidian Canvas (`.canvas`), Mermaid v11, PlantUML | `markdown`, `mermaid`, `plantuml` |
| **Localization & Modding** | JSON / JSONC, GNU Gettext (`.po`/`.pot`), Project Fluent (`.ftl`), ARB / XLIFF, Minecraft 1.21+ `.mcfunction` | `mcfunction` |

## Cross-Cutting Features (`features`)

| Feature (`--feature`) | Capabilities & Guardrails |
| :--- | :--- |
| `docker` | `Dockerfile` / `Containerfile` security (`GF030`–`GF034`), `.dockerignore`, embedded `RUN` AST bridges |
| `git-hooks` | `lefthook` Git hooks (`pre-commit`, `commit-msg` Conventional Commits `GF077`, `pre-push`) |
| `ci-github` | GitHub Actions hardening (`permissions`, SHA/tag pinning, anti-injection, `actionlint`/`zizmor`) |
| `task-runner` | `Taskfile.yml`, `justfile`, and reproducible `mise.toml` toolchain pinning |
| `ui` | `Code`/`Forme` segregation, Design Tokens (`GF060`–`GF061`), and static `a11y` checks (`GF066`) |
| `i18n` | Key-symmetric HTML-free `Texte` dictionaries (`GF062`), ICU / Gettext / Fluent / ARB / XLIFF |
| `content` | Editorial Markdown / MDX purity (`GF063`), YAML 1.2 frontmatter, heading hierarchy, and anchors |
| `tdd` | TDD Fortress (`GF076`): `LCOV` line coverage (`GF050`), mutation score (`GF052`), `1:1` test parity |
| `storybook` | Mandatory `.stories.tsx` companion parity (`GF076`) |
| `panda-css` | Zero-runtime Panda CSS guardrails (`panda.config.*`, `styled-system/`) |
| `m3e` | Material Design 3 Expressive (tonal pairing, Spatial/Effects springs, `48dp` touch targets) |
| `w3c` | W3C HTML5 content models, WAI-ARIA 1.2, and WCAG 2.2 AA/AAA compliance |
| `ai-ml` | ML / Deep Learning & LLM Agent governance (`PyTorch`, `Keras 3`, `LangChain`/`LangGraph`) |
| `diagrams` | Diagrams-as-Code (`Mermaid` v11 & `PlantUML`) |

## Frameworks & Ecosystems (`frameworks`)

- **Web, Edge & Node.js**: `react`, `astro`, `nextjs`, `react-router`, `cloudflare-workers`, `drizzle`, `nodejs`, `express`, `mongoose`
- **Python & AI/ML**: `fastapi`, `django`, `nicegui`, `pytorch`, `tensorflow`, `langchain`
- **Backend, Mobile & Databases**: `cargo-workspace`, `symfony`, `doctrine`, `flutter`, `postgresql`, `mariadb`, `docker-compose`
- **Knowledge, Academic & Modding**: `obsidian`, `quarto`, `jupyter`, `minecraft-mod`, `kilt`, `datapack`

## Proportional Workspace Archetypes (`[project] archetype`)

| Archetype | Intended Repository |
| :--- | :--- |
| `minimal` | Bare governance workspace with zero assumed programming language |
| `scripts` | Practical automation/installer repositories (`install.sh`, `setup.ps1`, PEP 723 `.py`) |
| `infra` | Infrastructure & container stacks (`compose.yaml`, `Dockerfile`, `stacks/`) |
| `knowledge` | Obsidian vaults and pure Markdown / JSON Canvas knowledge bases |
| `academic` | Data science & academic repositories (Jupyter `.ipynb` & Quarto `.qmd`) |
| `software` | Full software engineering workspaces enforcing strict 6-domain segregation |


## Mutation Testing Stack (`GF052` — `100%` Kill Rate Default)

| Language | Runner | Command | Report Path | Hardened Config (`GF081`) |
| :--- | :--- | :--- | :--- | :--- |
| `rust` | `cargo-mutants` | `cargo mutants --output mutants.out` | `mutants.out/outcomes.json` | `mutants.toml` |
| `typescript` | `Stryker` | `pnpm exec stryker run` | `reports/mutation/mutation.json` | `stryker.config.json` |
| `python` | `mutmut` | `uv run mutmut run && uv run mutmut results --json > reports/mutation/mutmut.json` | `reports/mutation/mutmut.json` | `pyproject.toml` |
| `go` | `gremlins` | `gremlins unleash --output reports/mutation/gremlins.json` | `reports/mutation/gremlins.json` | `.gremlins.yml` |
| `kotlin` | `PITest` | `./gradlew pitest` | `build/reports/pitest/mutations.xml` | `build.gradle.kts` |
| `csharp` | `Stryker.NET` | `dotnet stryker --reporter json` | `StrykerOutput/reports/mutation-report.json` | `stryker-config.json` |
| `php` | `Infection` | `vendor/bin/infection --logger-stryker=report:reports/mutation/mutation.json` | `reports/mutation/mutation.json` | `infection.json5` |
| `dart` | `mutation_test` | `dart run mutation_test --output reports/mutation` | `reports/mutation/mutation.json` | `pubspec.yaml` |
