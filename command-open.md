# open / close

Start and stop a resident background process for faster multi-command workflows.

## Synopsis

```
officecli open <file>
officecli close <file>
```

## Description

### open

Starts a background resident process that keeps the document loaded in memory. All subsequent commands targeting this file communicate with the resident via named pipes, avoiding repeated file I/O. This dramatically improves performance for multi-step workflows.

If a resident process is already running for the file, the command sends a `__set-idle-timeout__` RPC to upgrade the child's idle timeout to the interactive default (12 min), ensuring long-session contracts are honored even for residents auto-started by `create`.

**Auto-start on any first command:** Every command (not just `create`) now auto-starts a resident process on first access if none is running (60-second idle timeout). This eliminates file-lock conflicts when multiple commands run in quick succession without an explicit `open`. Opt out with `OFFICECLI_NO_AUTO_RESIDENT=1` (e.g. sandbox environments where named pipes may be unreliable).

### close

Stops the resident process for the specified file, **flushing any pending in-memory changes to disk**. After closing, commands revert to direct file access mode. See [Deferred flush — reading the file with another tool](#deferred-flush--reading-the-file-with-another-tool) below for why this step matters.

## Arguments

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `file` | FileInfo | Yes | - | Office document path (`.docx`, `.xlsx`, `.pptx`) |

## Options

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `--json` | bool | No | `false` | Output result as JSON envelope |

## Resident Mode Details

### Named Pipe Communication
Each resident process creates two named pipes:
- **Main pipe**: Handles command execution (serialized with a semaphore lock)
- **Ping pipe**: Always responsive for connection checks and shutdown signals

### Idle Timeout
The resident shuts down after an idle period — **12 minutes** after an explicit `open`, or **60 seconds** for a resident auto-started by another command. The timer resets on every command. (Separately, a dirty document is flushed to disk shortly after going idle — adaptive 2–10s by default — without shutting down; see [When the file on disk is refreshed](#when-the-file-on-disk-is-refreshed).)

### Command Serialization
Commands are executed sequentially. Only one command runs at a time, ensuring data integrity.

### Automatic Fallback
All commands (view, get, set, add, etc.) automatically detect whether a resident is running. If a resident is available, the command routes through it. Otherwise, the command falls back to direct file access. This means you can use the same command syntax regardless of mode.

## Deferred flush — reading the file with another tool

While a resident process is alive, every mutation (`set`, `add`, `remove`, `batch`) is applied to the **in-memory** document and reported as success, but the file on disk is **not rewritten on each command**. This is intentional — it avoids re-serializing the whole document on every command.

### When the file on disk is refreshed

There are four flush triggers — two automatic (time-based) and two explicit (commands). Each either keeps the resident running or stops it:

| Trigger | Type | When | Flushes to disk | Resident after |
|---------|------|------|:---:|----------------|
| **idle auto-save** | automatic | shortly after the last command (adaptive 2–10s, scaled to the document's measured save cost), if there are unsaved changes | ✅ | **keeps running** (stays fast) |
| **idle shutdown** | automatic | after the idle timeout with no commands (60s for an auto-started resident, 12 min after an explicit `open`) | ✅ | **stops** (releases the file) |
| **`save`** | explicit | immediately | ✅ | **keeps running** (stays fast) |
| **`close`** | explicit | immediately | ✅ | **stops** (releases the file) |

In short: **save = flush + keep**, **close = flush + stop** — and the resident does each automatically when it goes idle (auto-save first, auto-shutdown later). Auto-save firing does not extend the resident's life — the idle-shutdown clock still runs from the last command.

The auto-save timing is one policy knob, `OFFICECLI_RESIDENT_FLUSH`:

| Value | Behavior |
|-------|----------|
| `auto` (default) | idle debounce adapts to the document: 4 × the smoothed save duration, clamped to 2–10s. Typical documents flush ~2s after going idle; a data-heavy workbook whose save takes seconds backs off automatically. |
| `each` | flush **before every mutation command returns** — success implies the change is on disk. The deterministic choice for pipelines where another program reads the file after each command; keeps the resident (and its parse cache) alive. |
| `<seconds>` | fixed idle debounce (the pre-adaptive behavior; also settable via the legacy `OFFICECLI_RESIDENT_IDLE_SAVE_SECONDS`) |
| `off` / `0` | never auto-flush; only `save`/`close`/shutdown write to disk |

The consequence to be aware of between flushes:

| Reader | Sees your latest edit? |
|--------|:---:|
| Any OfficeCLI command (`get`, `view`, `query`, `dump`, …) — routes **through** the resident | ✅ immediately |
| A third-party tool opening the file **directly** — python-docx, PizZip, openpyxl, pandas, Microsoft Word, a fresh process | ❌ sees the *pre-edit* file until you flush |

So a sequence like `set` → success → *immediately open the file in python-docx* will read the **old** content, even though the edit succeeded. This is not data loss — the change is held in the resident's memory; the idle auto-save writes it shortly after the session goes idle (typically ~2s), and `save`/`close` write it at once. When the external read happens right after the edit, flush explicitly rather than relying on the timer.

**Correct usage when another program needs to read the result:**

```bash
officecli set report.docx /body/p[1] --prop bold=true
officecli save report.docx           # flush to disk, KEEP the resident running (stays fast)
python my_reader.py report.docx      # third-party reader now sees the edit
officecli set report.docx /body/p[2] --prop italic=true   # still fast
officecli close report.docx          # final flush + stop the resident when done
```

Use [`save`](command-save) for a **mid-session** flush (you have more edits coming) and `close` when you are finished with the file. Both write the same bytes to disk; `save` keeps the resident alive so later commands stay fast, `close` releases the file.

> **v1.0.121+:** `save` and `close` are graceful no-ops when no resident is running (each command already writes at exit — there's nothing to flush). This makes the `edit … then close` habit safe to script even when the resident has already timed out.

Or skip the resident entirely so every command opens-once / saves-once and the disk file is always current:

```bash
export OFFICECLI_NO_AUTO_RESIDENT=1
officecli set report.docx /body/p[1] --prop bold=true   # written to disk immediately
python my_reader.py report.docx
```

The trade-off is per-command file I/O (slower for long multi-step workflows), which is exactly what resident mode exists to avoid — so prefer `close` at the end of a batch of edits rather than disabling the resident, unless an external program must read between every command.

## Examples

```bash
# Start resident process
officecli open report.docx

# Run multiple commands (automatically uses resident)
officecli view report.docx text
officecli set report.docx /body/p[1] --prop bold=true
officecli add report.docx /body --type paragraph --prop text="New paragraph"
officecli set report.docx /body/p[2] --prop style=Heading1

# Save and close
officecli close report.docx
```

```bash
# Multi-step Excel workflow
officecli open data.xlsx
officecli set data.xlsx /Sheet1/A1 --prop value="Header" --prop bold=true
officecli set data.xlsx /Sheet1/A2 --prop value=100
officecli set data.xlsx /Sheet1/A3 --prop formula="=SUM(A2:A2)"
officecli close data.xlsx
```

## Notes

- The `open` command waits up to 5 seconds for the resident to become responsive.
- You cannot use `create` on a file that has an active resident process.
- If the resident crashes or is killed, subsequent commands automatically fall back to direct mode.

## See Also

- [save](command-save) - Flush to disk without stopping the resident (mid-session reads by other tools)
- [Command Reference](command-reference)
- [batch](command-batch) - Alternative for multi-command workflows

---
*Based on OfficeCLI v1.0.64*
