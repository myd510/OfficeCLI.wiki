# view

View document content in various display modes.

## Synopsis

```
officecli view <file> <mode> [options]
```

## Description

Displays document content in one of five modes. Read-only.

## Arguments

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `file` | FileInfo | Yes | - | Office document path |
| `mode` | string | Yes | - | View mode (see below) |

## Options

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `--start` | int | No | - | Start line/paragraph/slide number |
| `--end` | int | No | - | End line/paragraph/slide number |
| `--max-lines` | int | No | - | Maximum output lines (truncates with total count) |
| `--type` | string | No | - | Issue type filter (issues mode only): `format`, `content`, `structure` |
| `--limit` | int | No | - | Maximum number of results |
| `--cols` | string | No | - | Column filter, comma-separated (Excel only, e.g., `A,B,C`) |
| `--json` | bool | No | `false` | Output as structured JSON |
| `--browser` | bool | No | `false` | Open HTML output in default browser (html mode only) |
| `-o` / `--out` | path | No | - | Output file path (screenshot mode) |
| `--screenshot-width` | int | No | - | Screenshot pixel width (screenshot mode) |
| `--screenshot-height` | int | No | - | Screenshot pixel height (screenshot mode) |
| `--grid` | int / bare flag | No | - | Render multiple pages/slides as a thumbnail contact sheet of N columns (screenshot mode, docx + pptx). Bare `--grid` (no value) auto-picks a column count from page/slide count. On Windows, pptx renders through native PowerPoint and docx through real Word when `--render native|auto`. |
| `--render` | string | No | `auto` | Rendering path for screenshot/stats: `auto`, `native`, `html`. `native` uses the OS Word backend (docx) or installed PowerPoint app (pptx) on Windows; `html` forces the cross-platform HTML pipeline; `auto` prefers native when available. |
| `--page-count` | bool | No | `false` | Stats mode: report total page count (Word native when available, headless-browser HTML fallback otherwise) |
| `--range` | string | No | - | Restrict output to a region. **Screenshot mode:** an xlsx cell range (`Sheet1!A1:C3` or `/Sheet1/A1:C3`) or any element data-path (`/slide[1]/shape[@id=N]`, `/body/table[1]`) — the PNG is cropped to the target's bounding box. **Text mode (xlsx only, v1.0.134+):** a cell range or single cell — emits only the rows/cells inside the rectangle in the same `<A1>=<value>` line format, saving context on large sheets; corner order is normalized, sheet match is case-insensitive, `--json` subsets identically. docx/pptx text mode rejects `--range` (use `--start`/`--end` instead). Not the character-offset `range=` **prop** of `set` (that formats a text span like `3:7` — see [Word run set](word-run-set)). |

## View Modes

| Mode | Short | Description |
|------|-------|-------------|
| `text` | `t` | Plain text content with element paths. xlsx supports `--range Sheet1!A1:C10` (v1.0.134+) to emit only that rectangle instead of the whole sheet. |
| `annotated` | `a` | Text with formatting details (font, size, bold, style) |
| `outline` | `o` | Hierarchical document structure |
| `stats` | `s` | Statistics (style distribution, font usage, etc.) |
| `issues` | `i` | Detected formatting/content/structure problems |
| `html` | `h` | HTML preview (PowerPoint only) — outputs to stdout by default, or opens in browser with `--browser` |
| `screenshot` | - | PNG screenshot of the document. With `--render native` on Windows, exports through the installed Office app (docx → Word, pptx → PowerPoint). Otherwise renders the HTML preview and captures it via a headless browser (Playwright / Chrome / Edge / Firefox auto-detect). Defaults to first page/slide; use `--start`/`--end` for a range — pptx native stitches multiple slides vertically. Supports `-o`, `--screenshot-width/-height` (custom width keeps the slide aspect ratio; pptx default is the slide's 96-DPI native pixels), and (pptx only) `--grid N` for thumbnail grids. |
| `svg` | `g` | SVG render of a single slide (pptx). Use `--start N` to pick the slide. Inlines KaTeX for math. With `--browser`, opens in default browser; otherwise stdout. Format-handler plugins (e.g. `.hwpx`) can also serve SVG via the plugin's `ViewAsSvg`. |
| `pdf` | - | Export the document to PDF via an installed `exporter` plugin. `--out <path>` controls the output (defaults to sibling `<file>.pdf`). File lock is released before the plugin runs. |
| `forms` | `f` | List interactive form fields. Available for format-handler plugins that implement `ViewAsFormsJson`. |

## Output Format

The output format depends on the view mode and whether `--json` is used.

### Text/Annotated/Outline/Stats Modes

#### Text Output (default)

These modes output the raw content as a plain text string. The exact layout depends on the mode (e.g., `text` shows plain content, `annotated` includes formatting annotations, `outline` shows indented structure, `stats` shows tabulated statistics).

#### JSON Output (`--json`)

With `--json`, output is wrapped in a standard envelope. `stats`, `outline`, and `text` modes return **structured data** instead of plain text:

- **`text --json`**: Array of slides/sheets/paragraphs with text arrays
- **`outline --json`**: Array of structural objects (slide titles, shape counts, etc.)
- **`stats --json`**: Object with numeric fields (counts, distributions)
- **`annotated --json`**: Plain text in `Content` field (legacy format)

```json
{
  "success": true,
  "data": { ... }
}
```

For `annotated` mode, data is a `ViewResult` object: `{ "View": "annotated", "Content": "..." }`.

### Issues Mode

The `issues` mode detects formatting, content, and structure problems in the document. The output format differs between text and JSON.

Detected issue classes include:

- **Text overflow** (PPT shapes, Excel wrapText cells) — emitted as `Format` / `Warning`, ID prefix `O`. Includes a suggestion such as `suggest.height=2.5cm` (PPT) or `suggest.rowHeight=…pt per row` (Excel merged cells). This replaces the former standalone `check` command.
- **Low contrast** (PPT shapes with explicit dark text on the shape's own explicit dark `solidFill`) — `Format` / `Warning`, subtype `low_contrast`. Compares the shape's own srgbClr fill against its explicit run colors (skips scheme/inherited/translucent/lumMod runs, so false positives are rare). Filterable: `view <file> issues --type low_contrast`.
- **Missing alt text** on images (PPT) — `Format` / `Info`, ID prefix `F`.
- **Inconsistent fonts** within a single text box (PPT) — `Format` / `Info`, ID prefix `F`.
- **Slide without a title** (PPT) — `Structure` / `Warning`, ID prefix `S`.
- **Formula errors** `#REF!` / `#VALUE!` / `#NAME?` / `#DIV/0!` (Excel) — `Content` / `Error`, ID prefix `F`.
- **Word-specific** content issues (double spaces, duplicate punctuation, mixed CJK/Latin, empty paragraphs, first-line indent drift) — various types / severities.

Use `--type format|content|structure` to filter.

#### Issues Text Output (default)

Issues are grouped by type (Structure, Format, Content), with each issue showing its ID, path, message, context, and suggestion.

```
Found {N} issue(s):

{Type} Issues ({count}):
  [{Id}] {Path}: {Message}
       Context: "{context}"
       Suggestion: {suggestion}
```

Example:

```
Found 3 issue(s):

Structure Issues (1):
  [S1] /body/p[5]: Empty paragraph detected
       Context: ""
       Suggestion: Remove empty paragraph or add content

Format Issues (2):
  [F1] /body/p[2]/r[1]: Inconsistent font size
       Context: "This text uses 13pt"
       Suggestion: Use standard font size (11pt or 12pt)
  [F2] /body/p[7]/r[1]: Direct formatting overrides style
       Context: "Bold applied directly"
       Suggestion: Use a character style instead of direct bold
```

#### Issues JSON Output (`--json`)

With `--json`, issues are wrapped in the standard envelope:

```json
{
  "success": true,
  "data": {
    "Count": 3,
    "Issues": [
    {
      "Id": "S1",
      "Type": "Structure",
      "Severity": "Warning",
      "Path": "/body/p[5]",
      "Message": "Empty paragraph detected",
      "Context": "",
      "Suggestion": "Remove empty paragraph or add content"
    },
    {
      "Id": "F1",
      "Type": "Format",
      "Severity": "Warning",
      "Path": "/body/p[2]/r[1]",
      "Message": "Inconsistent font size",
      "Context": "This text uses 13pt",
      "Suggestion": "Use standard font size (11pt or 12pt)"
    }
    ]
  }
}
```

#### Issue Fields

| Field | Type | Description |
|-------|------|-------------|
| `Id` | string | Issue identifier (e.g., `S1`, `F1`, `C1`) prefixed by type |
| `Type` | string | Issue category: `Structure`, `Format`, or `Content` |
| `Severity` | string | Issue severity level (e.g., `Warning`) |
| `Path` | string | DOM path to the element with the issue |
| `Message` | string | Description of the problem |
| `Context` | string | Relevant text or content near the issue |
| `Suggestion` | string | Recommended fix for the issue |

## Format-Specific References

- [Word view](command-view-word) - Word view modes and output details
- [Excel view](command-view-excel) - Excel view modes and output details
- [PowerPoint view](command-view-ppt) - PowerPoint view modes and output details

## See Also

- [Command Reference](command-reference)
- [get](command-get) - Get specific elements by path
- [query](command-query) - Find elements by selector

---
## Screenshot examples

```bash
# First slide, default size
officecli view deck.pptx screenshot -o slide1.png

# Slide range, wide canvas
officecli view deck.pptx screenshot --start 1 --end 4 --grid 2 -o overview.png --screenshot-width 1920

# Word doc — native (Word) on Windows, HTML otherwise
officecli view report.docx screenshot --render auto -o page1.png

# PowerPoint slide range — native PPT export on Windows, stitched vertically
officecli view deck.pptx screenshot --render native --start 1 --end 4 -o overview.png

# Contact sheet — auto column count, one tile per page/slide
officecli view report.docx screenshot --grid -o contact.png
officecli view deck.pptx screenshot --grid 4 -o contact.png

# Page count
officecli view report.docx stats --page-count

# Screenshot cropped to a cell range or element
officecli view data.xlsx screenshot --range "Sheet1!A1:C10" -o region.png
officecli view deck.pptx screenshot --range "/slide[1]/shape[@id=100000]" -o shape.png

# Text mode restricted to a cell range (v1.0.134+, xlsx only)
officecli view data.xlsx text --range "Sheet1!A1:C10"
```

---
*Based on OfficeCLI v1.0.134*
