# Ségrégation Architecturale des 6 Domaines

> [English](Six-Domains) | **Français**

`garde` impose une séparation hermétique entre six domaines orthogonaux (configurables via `[domains]` dans `garde-fou.toml`) :

1. **`Code` (`src/**`, `crates/**`, `app/**`)** : logique métier et structure sémantique pure — zéro CSS-in-JS, zéro littéral `#hex`/`px`, zéro `<svg>` inline, zéro URI `data:`, jamais d'import depuis `Scripts`, accessibilité statique `a11y` vérifiée (`GF060`, `GF065`, `GF066`).
2. **`Scripts` (`scripts/**`, `tools/**`)** : outillage autonome soumis aux plafonds SRP/secrets, jamais importé par `Code`, et obligatoirement couvert par des tests automatisés (`GF065`).
3. **`Forme` (`styles/**`, `tokens/**`, `panda.config.*`)** : Design Tokens primitifs confinés dans `tokens/` ; les feuilles CSS consomment exclusivement `var(--token)` sans `!important` ni texte traduisible (`GF061`).
4. **`Texte` (`locales/**`, `i18n/**`, `messages/**`)** : dictionnaires `i18n` purs (zéro HTML), strictement symétriques entre langues, parité de variables vérifiée et synchronisés avec les appels `t("...")` du `Code` (`GF062`).
5. **`Contenus` (`content/**`, `courses/**`, `docs/**`)** : Markdown/MDX éditorial pur comme source unique de vérité — zéro HTML brut hors blocs de code, hiérarchie de titres séquentielle, images avec `alt`, ancres valides (`GF063`).
6. **`Asset` (`assets/**`, `public/**`, `static/**`)** : médias et SVG confinés, sains (sans `<script>` ni `on*=`), sous plafond `max_asset_bytes` (`1 MiB`), sans liens brisés ni fichiers orphelins (`GF064`).
