# plugins

Manage and inspect installed OfficeCLI plugins. Plugins are sidecar processes that extend support to additional formats (`.doc`, `.hwpx`, `.pdf` export, etc.) without bloating the main binary or coupling external implementations to its license.

## Synopsis

```bash
officecli plugins list [--json]
officecli plugins info <name> [--json]
officecli plugins lint <name> [--fixture <path>] [--json]
```

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `list` | List plugins discoverable in the standard search paths |
| `info <name>` | Show the full manifest for a single plugin |
| `lint <name>` | **`dump-reader` plugins only.** Runs `<plugin> dump <fixture>`, parses the emitted BatchItem stream, and verifies every `--prop` key on `add` commands is declared in the plugin's target-format `schemas/help/<target>/*.json`. Exits 1 on any unknown prop. Requires `--fixture <path>` (or `$OFFICECLI_LINT_FIXTURE`). Does not apply to `exporter` or `format-handler` plugins. |

## Plugin kinds

| Kind | Purpose | Lifecycle | IPC |
|------|---------|-----------|-----|
| `dump-reader` | Read a foreign format (e.g. `.doc`) and emit OfficeCLI batch items for replay into a sibling native file (`.docx`/`.xlsx`/`.pptx`). Cache is keyed by mtime. | Short-lived | None — JSONL on stdout |
| `exporter` | Render native content into a foreign target (e.g. `.pdf`). Source path is read-only. | Short-lived | None — plain CLI |
| `format-handler` | Own a foreign format end-to-end (e.g. `.hwpx`, `.hwp`). Holds the file open for the whole session and serves all document operations. | Long-lived | stdin/stdout JSONL frames + named-pipe RPC |

`engine` and `transformer` kinds are reserved for future use.

## Discovery order

For `(kind, ext)`, the first match wins:

1. `$OFFICECLI_PLUGIN_<KIND>_<EXT>` env var (absolute path)
2. `~/.officecli/plugins/<kind>/<ext>/plugin[.exe]`
3. `<officecli-dir>/plugins/<kind>/<ext>/plugin[.exe]`
4. PATH lookup — `officecli-<kind>-<ext>` or `officecli-<ext>`

`<kind>` uses kebab-case (`dump-reader`, `format-handler`, `exporter`).

## How plugins are invoked

- **Unknown extension** (e.g. `officecli view foo.doc text`) — main routes through the plugin registry; if a `dump-reader` is installed it migrates to a sibling native file before opening.
- **`view <file> pdf [--out <path>]`** — runs through an `exporter` plugin (file lock is released first).
- **All verbs on a `format-handler` extension** — `view html / view forms / create / get / set / add / remove / move` proxy through a long-lived plugin session over named-pipe RPC.

## Examples

```bash
# List installed plugins
officecli plugins list
officecli plugins list --json

# Inspect one
officecli plugins info officecli-doc

# Lint a dump-reader plugin's prop coverage against schema (fixture required)
officecli plugins lint officecli-doc --fixture tests/sample.doc
```

## See Also

- [view](command-view) — `view <file> pdf`, `forms`, `svg` modes can route through plugins

---
*Based on OfficeCLI v1.0.97*
