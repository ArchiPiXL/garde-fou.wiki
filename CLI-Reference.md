# CLI & Workflows Reference

> **English** | [Français](Reference-CLI-FR)

## Project Bootstrapping (`garde init`)

```bash
garde init
garde init -i
garde init -y
garde init my-service --lang rust --feature docker,git-hooks
garde init ui-portal --lang typescript --framework astro --feature ui,i18n,content,docker
garde init orders-api --lang python --framework fastapi --feature docker,ci-github
```

## Analysis, Watch & TUI (`garde check`, `garde tui`)

```bash
# Fast incremental check on staged files (pre-commit & AI agents)
garde check --staged --format agent

# Full uncached check with strict external scanners, LCOV gate, and color control
garde check --no-cache --strict-tools --lcov lcov.info --color auto

# OASIS SARIF 2.1.0 export for GitHub Code Scanning
garde check --format sarif

# Real-time watch mode on save (250 ms poll + 120 ms debounce, zero FFI dependencies)
garde check --watch

# 3-tab interactive cockpit (Live Diagnostics, Checkbox Configurator, Cache)
garde tui
garde check -i
```

## Configuration, Cache & Governance (`config`, `cache`, `sync`, `lock`, `commit-msg`)

```bash
# Lossless interactive configurator for garde-fou.toml (radio archetype + checkboxes)
garde config

# BLAKE3 cache management (.garde-fou-cache/)
garde cache status
garde cache prune
garde cache clean

# Sync modular AGENTS.md block, .agents/skills/ (skills.sh), and garde.lock
garde sync

# Cryptographically seal garde-fou.toml into garde.lock (BLAKE3)
garde lock

# Validate a Conventional Commits message (Git commit-msg hook)
garde commit-msg .git/COMMIT_EDITMSG
```

## Surgical Uninstall (`uninstall`, `eject`)

```bash
garde uninstall --project --dry-run
garde eject -y
garde uninstall --self --dry-run
```
