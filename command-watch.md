# watch / unwatch

Live HTML preview server that auto-refreshes when the document changes.

## watch

```
officecli watch <file> [--port N]
```

Starts an HTTP server that serves a live HTML preview of an Office document. The preview refreshes **only on officecli-mediated edits** (`set`, `add`, `remove`, `move`, `raw-set`, or edits routed through the resident server / MCP server). External edits (opening the file in Excel/Word/PowerPoint and saving, direct writes by other tools) do **not** trigger a refresh. Supports `.pptx`, `.docx`, and `.xlsx` files.

### Arguments

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `file` | FileInfo | Yes | - | Office document path (`.pptx`, `.docx`, `.xlsx`) |

### Options

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `--port` | int | No | `18080` | HTTP port for the preview server |

### Behavior

- Opens `http://localhost:{port}` in the default browser automatically.
- Monitors the document file and re-renders HTML on every modification.
- Any `set`, `add`, `remove`, `move`, or `raw-set` command on the same file triggers an incremental refresh.
- **Auto-scroll:** The preview automatically scrolls to the changed element after each update.
- **Word block-level diff:** Word watch uses server-side block diff with incremental SSE patches (replace/add/remove/style). Only changed blocks are sent, with fallback to full refresh when >60% blocks change. Supports version numbering with gap detection for disconnect recovery.
- Press `Ctrl+C` to stop the server, or use `unwatch` from another terminal.
- Works with both direct mode and resident mode.
- **Idle timeout:** Automatically shuts down after 5 minutes of inactivity (no connected clients and no file changes). Override with `OFFICECLI_WATCH_IDLE_SECONDS` environment variable (mirrors `OFFICECLI_RESIDENT_IDLE_SECONDS`).

### Examples

```bash
# Start live preview on default port
officecli watch slides.pptx

# Word document preview
officecli watch report.docx

# Excel spreadsheet preview
officecli watch data.xlsx

# Start on a custom port
officecli watch slides.pptx --port 3000

# In another terminal, make changes — preview auto-refreshes
officecli set slides.pptx /slide[1]/shape[1] --prop text="Updated!"
officecli add slides.pptx /slide[1] --type shape --prop text="New shape"
```

## HTTP API

The watch server also exposes an HTTP API for programmatic edits from the browser preview or scripts:

| Endpoint | Purpose | Payload |
|----------|---------|---------|
| `POST /api/send` | Run any single verb — `set`, `add` (including `add --from`), `remove`, `move`, `swap`, `get` | `{ "command": "set", "path": "/slide[1]/shape[1]", "props": {...} }` (canonical `path` key; the transitional `parent` alias for add is accepted) |
| `POST /api/batch` | Run a batch (same schema as CLI `batch`) atomically | `[ { command, path, props, ... }, ... ]` |
| `POST /api/switch` (v1.0.136+) | Retarget the running server to a **different document on the same port**, without dropping SSE connections or the port. Renders the new document first — any failure (`400` bad request, `404` missing file, `409` the target is already watched by another process — response body carries that process's port so the caller can reuse it, `500` render failure) leaves the currently-served document untouched. Marks and selection are per-document positional state and are always cleared on a successful switch; `version` resets to `0`. | `{ "file": "/abs/path/to/other.pptx" }` |
| `GET /api/status` (v1.0.136+) | Current document identity (`file`, `name`, `fmt`, `version`) — lets a client that reconnected after missing a `doc-switched` SSE event self-correct. | - |

> **Rename note (v1.0.129+):** the earlier `/api/edit` endpoint was renamed to `/api/send`. It now covers the full read/mutate/query verb set instead of just edits.

> **`doc-switched` SSE event (v1.0.136+):** connected SSE clients receive `{file, name, fmt, version}` (same shape as `GET /api/status`) after a successful `/api/switch`. The built-in preview script reloads the page (per-format scripts/styles don't survive a cross-format swap); a custom embedder should reset its own state machine on this event instead.
>
> **`--port 0` (v1.0.136+):** resolves to the OS-assigned ephemeral port after bind; the marker file and printed URL now record the real port instead of the literal `0` (which previously broke per-file discovery for `mark`/`goto`/`unwatch` on auto-assigned ports).

All API paths reuse the CLI vocabulary and produce byte-identical stdout so the browser and CLI agree on what happened. Mutations flow through the resident, so `watch` and any subsequent `set` / `add` in a terminal target the same in-memory DOM and stay coherent.

## unwatch

```
officecli unwatch <file>
```

Stops the watch preview server for the specified document from another terminal.

### Examples

```bash
officecli unwatch slides.pptx
```

## Interactive Selection

The watch preview supports interactive element selection for collaborative workflows with AI agents:

**Click selection (PPT / Word):**
- Click any element to select it (blue outline)
- Shift/Ctrl/Cmd+click to toggle element in/out of selection

**Rubber-band selection (PPT / Word):**
- Drag from empty space to draw a selection box
- Any element intersecting the box is selected
- Shift+drag adds to current selection; Esc cancels mid-drag

**Excel cell range selection:**
- Click a cell to select it (native green highlight + crosshair row/col headers)
- Click+drag across cells to select a rectangular range (fill handle shown at bottom-right)
- Shift+click extends the selection from the last anchor cell
- Ctrl/Cmd+click toggles individual cells in/out of the selection

**CLI integration:**

```bash
# Query currently-selected elements
officecli get slides.pptx selected --json

# Apply properties to all selected elements
officecli set slides.pptx selected --prop bold=true --prop color=FF0000

# Mark selected elements for review
officecli mark slides.pptx selected --prop color=yellow --prop note="Review"
```

Supports PowerPoint (shapes, pictures, tables, charts, connectors, groups), Word (top-level paragraphs, tables), and Excel (individual cells and rectangular cell ranges).

## Excel Inline Cell Editing

Double-click any Excel cell in the watch preview to edit its value inline:

- The inline editor shows the cell's **formula** if one exists (e.g. `=SUM(A1:A10)`), otherwise the displayed text
- Press **Enter** or **Tab** to commit, **Esc** to cancel
- The editor auto-widens to fit long formula content
- On commit, the watch server spawns `officecli set` in the background and triggers an SSE refresh — the file is updated exactly as if you had run the CLI command manually

```bash
# Equivalent to double-clicking cell B2 and typing a new value
officecli set data.xlsx /Sheet1/B2 --prop value="=SUM(A1:A10)"
```

## Excel Chart Drag-to-Reposition

Charts in the Excel watch preview are rendered as absolute-positioned overlays (not inside the spreadsheet table). You can drag any chart to reposition it:

- Drag the chart to move it; a placeholder box shows the target position while dragging
- On drop, the watch server writes the new position via `officecli set`
- The position persists across subsequent SSE refreshes

## Marks (Review Annotations)

Attach live annotations to elements via the [`mark`](command-mark) command. Marks render as highlights with tooltips in the browser preview and sync across all connected clients via SSE.

```bash
officecli mark report.docx /p[3] --prop find="TODO" --prop color=yellow --prop tofix="Add details"
officecli get-marks report.docx --json
officecli unmark report.docx --path /p[3]
```

## Notes

- Available for `.pptx`, `.docx`, and `.xlsx` files.
- **PowerPoint:** Slide navigation UI, connector arrowheads, custom geometry, 3D effects, gradients, 3D models (Three.js), zoom objects. Equations via KaTeX.
- **Word:** Full formatting with style inheritance, tables (floating, conditional formatting, theme borders), images (anchored, crop), drop caps, multi-column sections, footnotes/endnotes (numbering format), TOC, charts (SVG), equations (KaTeX), run borders/shading, CJK support, headers/footers, page layout from OOXML.
- **Excel:** Cell formatting, merged cells, frozen panes, hidden rows/cols, embedded charts (SVG, absolute-positioned overlays), sheet tabs, RTL/i18n support, formula evaluation. Row-level incremental diff with fallback to full refresh on structural change or chart reposition. Native green cell selection with range highlight and fill handle. Double-click inline cell editing. Drag-to-reposition charts.

## See Also

- [view html](command-view-ppt) - One-time HTML preview
- [open / close](command-open) - Resident mode for fast workflows
- [mark / unmark / get-marks](command-mark) - Live review annotations
- [get selected](command-get) - Query selected elements
- [set selected](command-set) - Apply changes to selected elements
- [Command Reference](command-reference)

---
*Based on OfficeCLI v1.0.137*
