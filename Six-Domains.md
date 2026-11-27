# Six-Domain Architectural Segregation

> **English** | [Français](Six-Domaines-FR)

`garde` enforces hermetic separation across six orthogonal domains (configurable via `[domains]` in `garde-fou.toml`):

1. **`Code` (`src/**`, `crates/**`, `app/**`)**: pure business logic and semantic UI structure — zero CSS-in-JS, zero raw `#hex`/`px` literals, zero inline `<svg>`, zero `data:` URIs, never imports from `Scripts`, static `a11y` verified (`GF060`, `GF065`, `GF066`).
2. **`Scripts` (`scripts/**`, `tools/**`)**: standalone developer and CI tooling subject to SRP/secret caps, never imported by `Code`, and covered by automated tests (`GF065`).
3. **`Forme` (`styles/**`, `tokens/**`, `panda.config.*`)**: primitive Design Tokens confined strictly to `tokens/`; component stylesheets consume `var(--token)` exclusively without `!important` or translatable copy (`GF061`).
4. **`Texte` (`locales/**`, `i18n/**`, `messages/**`)**: pure `i18n` dictionaries (zero HTML), 100% key-symmetric across locales, placeholder-checked, and synchronized with `t("...")` calls in `Code` (`GF062`).
5. **`Contenus` (`content/**`, `courses/**`, `docs/**`)**: pure editorial Markdown/MDX as Single Source of Truth — zero raw HTML outside code blocks, sequential heading hierarchy, images with `alt`, valid anchors (`GF063`).
6. **`Asset` (`assets/**`, `public/**`, `static/**`)**: confined static media and sanitized SVGs (no `<script>` or `on*=`), within `max_asset_bytes` (`1 MiB`), with zero broken links or unreferenced orphans (`GF064`).
