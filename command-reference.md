# OfficeCLI Command Reference

OfficeCLI is a command-line tool for reading, creating, and modifying Office documents (`.docx`, `.xlsx`, `.pptx`) using a DOM-like path system. It operates on OpenXML format files without requiring Microsoft Office.

## Supported Formats

| Format | Extensions | Read | Modify | Create |
|--------|-----------|------|--------|--------|
| Word | `.docx` | Yes | Yes | Yes |
| Excel | `.xlsx` | Yes | Yes | Yes |
| PowerPoint | `.pptx` | Yes | Yes | Yes |

## Commands Overview

| Command | Purpose | Modifies Document | Reference |
|---------|---------|:-:|---|
| [create](command-create) / `new` | Create a blank Office document | - | [details](command-create) |
| [open](command-open) | Start resident process (keep document in memory) | No | [details](command-open) |
| [save](command-save) | Flush pending in-memory changes to disk (keeps resident running) | Yes | [details](command-save) |
| [close](command-open) | Stop resident process and flush changes to disk | Yes | [details](command-open) |
| [view](command-view) | View document content in various modes | No | [details](command-view) |
| [get](command-get) | Get a document node by DOM path | No | [details](command-get) |
| [query](command-query) | Query elements with CSS-like selectors | No | [details](command-query) |
| [set](command-set) | Modify element properties | Yes | [details](command-set) |
| [add](command-add) | Add new elements to the document | Yes | [details](command-add) |
| [remove](command-remove) | Remove an element | Yes | [details](command-remove) |
| [move](command-move) | Move an element to a new position | Yes | [details](command-move) |
| [raw](command-raw) | View/modify raw XML of document parts | Varies | [details](command-raw) |
| [validate](command-validate) | Validate document against OpenXML schema | No | [details](command-validate) |
| [batch](command-batch) | Execute multiple commands in a single pass (standalone = one open/save; through a resident the save is deferred) | Yes | [details](command-batch) |
| [dump](command-dump) | Serialize document into a replayable batch script (`.docx`; round-trip via `batch`) | No | [details](command-dump) |
| [refresh](command-refresh) | Recalculate TOC page numbers / PAGE / NUMPAGES / cross-references (`.docx`) | Yes | [details](command-refresh) |
| [plugins](command-plugins) | List / inspect / lint installed plugins (`dump-reader`, `exporter`, `format-handler` kinds) | No | [details](command-plugins) |
| `view <file> pdf` | Export to PDF via an installed `exporter` plugin (replaces standalone `export` command) | Read-only | [view](command-view) |
| [watch](command-watch) | Live HTML preview with auto-refresh (PPT, Word, Excel) | No | [details](command-watch) |
| [unwatch](command-watch) | Stop watch preview server | No | [details](command-watch) |
| [mark](command-mark) | Attach review annotations to elements (requires watch) | No | [details](command-mark) |
| [unmark](command-mark) | Remove marks by path or all | No | [details](command-mark) |
| [get-marks](command-mark) | List all marks in the document | No | [details](command-mark) |
| [goto](command-goto) | Push scroll target to watching browser(s) (paragraph / table / row / cell / slide) | No | [details](command-goto) |
| [merge](command-merge) | Template merge with `{{key}}` placeholders | Yes | [details](command-merge) |
| [mcp](command-mcp) | Built-in MCP server for AI agents | No | [details](command-mcp) |
| [skills](command-skills) | Install skill definitions for AI agent clients | No | [details](command-skills) |
| [install](command-install) | One-step setup: binary + skills + MCP | No | [details](command-install) |

## JSON Envelope (`--json`)

All commands with `--json` return a unified envelope format:

**Success:**
```json
{ "success": true, "data": { ... }, "warnings": [...] }
```

**Success (text result):**
```json
{ "success": true, "message": "Updated /slide[1]/shape[1]: bold=true" }
```

**Error:**
```json
{
  "success": false,
  "error": {
    "error": "Slide 50 not found (total: 8)",
    "code": "not_found",
    "suggestion": "Valid Slide index range: 1-8",
    "validValues": null
  }
}
```

**Error codes:** `not_found`, `invalid_value`, `unsupported_property`, `invalid_path`, `unsupported_type`, `missing_property`, `file_not_found`, `file_locked`, `invalid_selector`

## CLI Configuration

```bash
officecli config log true    # Enable command logging
officecli config log false   # Disable command logging
```

## Built-in Help (Three-Layer Navigation)

OfficeCLI has a built-in, schema-driven help system. Every entry point starts with the `help` verb — a bare `officecli pptx set` (no `help`) is rejected as an unrecognized argument. Navigate from broad overview to specific property detail:

```bash
# Layer 1: All elements for a format+verb
officecli help pptx set

# Layer 2: One element in detail (full property table lives here — see below)
officecli help pptx set shape
```

Replace `pptx` with `docx` or `xlsx`; replace `set` with `add`, `get`, `query`, or `remove`. There's no third `shape.fill`-style single-property drill-down — `officecli help pptx set shape.fill` fails ("unknown element 'shape.fill'"); property-level detail (format, examples, aliases) already lives inside the Layer 2 element page, one row per property.

## Auto-Fix XML Encoding

When opening a file fails due to an unsupported XML encoding declaration (e.g., files created by python-pptx with `encoding="ascii"`), OfficeCLI automatically rewrites all XML declarations to `encoding="UTF-8"` and retries. No manual intervention is required.

## Property Auto-Correction

When a property name is misspelled by exactly 1 character (Levenshtein distance 1), OfficeCLI auto-corrects it and issues a warning:

```
Auto-corrected 'valu' to 'value'
```

Additionally, bare `key=value` arguments (without `--prop`) are detected and flagged:

```
Bare property 'text=Hello' ignored. Did you mean: --prop text=Hello
```

## CSV Import

Import CSV/TSV data into an Excel sheet:

```bash
officecli add data.xlsx /Sheet1 --type csv --prop data="Name,Age\nAlice,30\nBob,25" --prop hasHeader=true --prop startCell=A1
```

- Auto-detects data types: numbers, dates (ISO 8601), booleans, formulas
- `hasHeader=true`: sets AutoFilter on header row and freezes pane below
- Delimiter: comma (default), or tab for TSV

## Auto-Update

OfficeCLI performs a daily background version check (at most once per 24 hours). If a newer version is available, a notification is displayed after command output. The check is non-blocking and does not affect command execution. Update info is cached locally.

## Global Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--json` | bool | `false` | Output as structured JSON instead of plain text. Available on: `create`, `open`, `close`, `view`, `get`, `query`, `validate`, `batch`. |
| `--output-schema-crc` | flag | - | (v1.0.134+) Must be the sole argument: `officecli --output-schema-crc`. Prints a CRC32 fingerprint (e.g. `3c0c45c8`) of the embedded `schemas/help/**` tree — every schema file's canonical name + bytes, sorted. A fingerprint, not a version: no ordering semantics. Downstream automation pins this value and re-checks after a binary upgrade — unchanged means the documented property surface is byte-identical (safe to upgrade without re-verification); changed means re-check before resuming. Covers schema files only, not code-level serialization behavior (e.g. JSON field order). Superseded a short-lived `officecli crc` subcommand form. |

## Operating Modes

### Resident Mode (default)
Every command auto-starts a background resident on first access (unless `OFFICECLI_NO_AUTO_RESIDENT=1`), keeping the document in memory so subsequent commands communicate via named pipes with near-zero latency. Mutations apply in memory; the disk file is flushed by `save`/`close` or the idle auto-save / idle shutdown — see [When the file on disk is refreshed](command-open#when-the-file-on-disk-is-refreshed). `open`/`close` make the session explicit (and raise the idle timeout to 12 min).

```
officecli open report.docx
officecli view report.docx text
officecli set report.docx /body/p[1] --prop bold=true
officecli close report.docx
```

### Direct Mode (`OFFICECLI_NO_AUTO_RESIDENT=1`)
With auto-resident disabled, each command opens the document, performs the operation, and saves (if modified) before exiting — the disk file is always current, at the cost of file I/O per command.

### Batch Mode
Execute multiple commands in a single pass via JSON input. Best for applying many changes together. Standalone it is one open/save cycle; through a resident it defers the disk write like other commands.

```
officecli batch report.docx --input commands.json
```

## Path System

OfficeCLI uses a DOM-like path system to address document elements. Paths are hierarchical with 1-based indexing (XPath convention).

See format-specific references: [Word](word-reference), [Excel](excel-reference), [PowerPoint](powerpoint-reference).

### Quick Examples

| Format | Example Path | Description |
|--------|-------------|-------------|
| Word | `/body/p[1]` | First paragraph |
| Word | `/body/tbl[1]/tr[2]/tc[3]` | Table 1, row 2, cell 3 |
| Word | `/header[1]` | First header |
| Excel | `/Sheet1/A1` | Cell A1 on Sheet1 |
| Excel | `/Sheet1/row[5]` | Row 5 on Sheet1 |
| PowerPoint | `/slide[1]/shape[2]` | Shape 2 on slide 1 |
| PowerPoint | `/slide[3]/table[1]/tr[1]/tc[2]` | Table cell on slide 3 |

## Units and Values

### Dimension Units
OfficeCLI accepts dimensions with unit suffixes. Without a suffix, values are interpreted as EMU (English Metric Units).

| Unit | Suffix | EMU Equivalent |
|------|--------|---------------|
| EMU | (none) | 1 |
| Centimeters | `cm` | 360,000 |
| Inches | `in` | 914,400 |
| Points | `pt` | 12,700 |
| Pixels | `px` | 9,525 |

Example: `--prop width=2.54cm` is equivalent to `--prop width=914400`

**Negative values** are accepted for position properties (`x`, `y`, `left`, `top`) to place elements outside slide boundaries or to the left/above the slide origin.

### Twips (Word-specific)
Word document properties like indents, margins, and spacing use twips (1/20th of a point). 1 inch = 1440 twips.

### Color Values
- Hex RGB: `#FF0000` (red), `#00FF00` (green)
- Theme colors (PowerPoint): `accent1`-`accent6`, `dk1`, `dk2`, `lt1`, `lt2`, `tx1`, `tx2`, `bg1`, `bg2`, `hlink`, `folhlink`
- Named colors (Word highlight): `yellow`, `green`, `cyan`, `magenta`, `blue`, `red`, `darkBlue`, `darkCyan`, `darkGreen`, `darkMagenta`, `darkRed`, `darkYellow`, `darkGray`, `lightGray`, `black`

### Boolean Values
Truthy: `true`, `1`, `yes`
Falsy: `false`, `0`, `no`, `""` (empty string)

### Index Conventions
- **Path indices are 1-based**: `/body/p[3]` = third paragraph (XPath convention)
- **`--index` parameter is 0-based**: `--index 0` = first position (array convention)

## Property System

The `set` and `add` commands use `--prop key=value` pairs. Property keys are **case-insensitive**.

See format-specific references: [Word](word-reference), [Excel](excel-reference), [PowerPoint](powerpoint-reference).

## Color Format

### Output

All hex color values now include the `#` prefix: `#FF0000` (was `FF0000`).

- Gradient format: `gradient;#C1;#C2;angle` or `linear;#C1;#C2;angle`
- Scheme colors (`accent1`) and special values (`none`, `auto`) are unchanged

### Input

Colors accept multiple formats:

- **Hex**: `FF0000`, `#FF0000`, `F00` (3-char shorthand)
- **Named colors**: `red`, `green`, `blue`, `white`, `black`, `yellow`, `cyan`, `magenta`, `orange`, `purple`, `pink`, `brown`, `gray`/`grey`, `silver`, `gold`, `navy`, `teal`, `maroon`, `olive`, `lime`, `coral`, `salmon`, `tomato`, `crimson`, `indigo`, `violet`, `turquoise`, `tan`, `khaki`, `beige`, `ivory`, `lavender`, `plum`, `orchid`, `chocolate`, `sienna`, `peru`, `wheat`, `linen`, `skyblue`, `steelblue`, `slategray`, `darkred`, `darkgreen`, `darkblue`, `darkcyan`, `darkmagenta`, `darkorange`, `darkviolet`, `deeppink`, `deepskyblue`, `lightgray`, `lightgreen`, `lightblue`, `lightyellow`, `lightpink`, `lightcoral`, `darkgray`, `dimgray`
- **RGB function**: `rgb(255,0,0)` (components 0-255)

### Selector Matching

`#FF0000` matches `FF0000` (prefix is normalized for comparison).

## Spacing Format

### Output

All spacing values include a unit suffix:

- `spaceBefore` / `spaceAfter`: `12pt` (was raw internal values)
- `lineSpacing`: `1.5x` (multiplier) or `18pt` (fixed)

### Input

Accepts unit-qualified strings:

- `spaceBefore` / `spaceAfter`: `12pt`, `0.5cm`, `0.5in`, bare number (backward compatible)
- `lineSpacing`: `1.5x` (multiplier), `150%` (= 1.5x), `18pt` (fixed), `0.5cm` / `0.5in` (fixed), bare number (backward compatible)

## Format-Specific Help

OfficeCLI provides built-in help for each format:

```
officecli docx [view|get|query|set|add|raw]
officecli xlsx [view|get|query|set|add|raw]
officecli pptx [view|get|query|set|add|raw]
```

---
*Based on OfficeCLI v1.0.139*
