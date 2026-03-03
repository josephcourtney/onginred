# Lore

## 1. High-level overview

### Core design principles

### Non-goals

---

## 2. Top-level commands

### `lore list`

Lists active mkdocs instances.

### `lore help`

General help, per-command help, and TUI keybinding help.

### Internal completion commands

* `lore __complete …` (hidden)
* `lore __complete_tui …` (hidden)

---

## 3. Cross-command concepts

### 3.1 Global options (all commands)

* `--config <file>`

  * Config override (supports `lore.toml`, `.loresettings`, `pyproject.toml`).
* `--exclude <glob>` (repeatable)
* `--include <glob>` (repeatable)

  * If present, only included paths are considered.
* `--format diff|patch|json|quiet`
* `--color auto|always|never`
* `--backend <id>`

  * Select the backend used for index/query/refactor planning.

---

#### Default behavior (normative)

* **TTY:** `--dry-run` + `--preview`
* **Non-TTY:** `--dry-run`; output depends on `--format`

---

## 4. Commands

### 4.1 `lore list`

#### Syntax

```
lore list [op-options] [common-options]
```


#### Exit code handshake (supported)

* `0`: list completions returned
* nonzero: error; shells SHOULD fall back to default behavior

