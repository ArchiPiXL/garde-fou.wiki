# Référence CLI & Workflows

> [English](CLI-Reference) | **Français**

## Initialisation de Projet (`garde init`)

```bash
garde init
garde init -i
garde init -y
garde init mon-service --lang rust --feature docker,git-hooks
garde init portail-ui --lang typescript --framework astro --feature ui,i18n,content,docker
garde init api-commandes --lang python --framework fastapi --feature docker,ci-github
```

## Analyse, Watch & TUI (`garde check`, `garde tui`)

```bash
# Analyse incrémentale ultra-rapide sur les fichiers stagés (pre-commit + agents IA)
garde check --staged --format agent

# Analyse complète sans cache avec scanners stricts, porte LCOV et contrôle couleur
garde check --no-cache --strict-tools --lcov lcov.info --color auto

# Export OASIS SARIF 2.1.0 pour GitHub Code Scanning
garde check --format sarif

# Surveillance temps réel sur sauvegarde (poll 250 ms + debounce 120 ms, zéro FFI)
garde check --watch

# Poste de pilotage interactif 3 onglets (Diagnostics Live, Configurateur, Cache)
garde tui
garde check -i
```

## Configuration, Cache & Gouvernance (`config`, `cache`, `sync`, `lock`, `commit-msg`)

```bash
# Configurateur interactif sans perte de garde-fou.toml (archétype radio + cases à cocher)
garde config

# Gestion du cache BLAKE3 (.garde-fou-cache/)
garde cache status
garde cache prune
garde cache clean

# Synchroniser le bloc modulaire AGENTS.md, les skills .agents/skills/ et garde.lock
garde sync

# Sceller cryptographiquement garde-fou.toml dans garde.lock (BLAKE3)
garde lock

# Valider un message de commit Conventional Commits (hook Git commit-msg)
garde commit-msg .git/COMMIT_EDITMSG
```

## Désinstallation Chirurgicale (`uninstall`, `eject`)

```bash
garde uninstall --project --dry-run
garde eject -y
garde uninstall --self --dry-run
```
