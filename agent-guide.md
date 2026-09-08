# Agent Navigation Guide

Quick reference for AI agents to find the right OfficeCLI wiki page.

## Decision Tree

| What do you want to do? | Go to |
|---|---|
| I know the format and element | `{format}-{element}-{operation}.md` |
| I know the command but not the format details | `command-{cmd}-{format}.md` |
| I want to see what's possible for a format | `{format}-reference.md` |
| I need to understand command syntax | `command-{cmd}.md` |
| I need to view/inspect a document first | `command-view-{format}.md` or `command-get-{format}.md` |
| I got an error | `troubleshooting.md` |
| I want a complete workflow example | `workflows.md` |

## File Naming Convention

| Pattern | Description | Example |
|---|---|---|
| `{format}-reference.md` | Format index (Layer 1) | `word-reference.md` |
| `{format}-{element}.md` | Element index (Layer 2) - includes get/remove/query inline + links to add/set | `word-table.md` |
| `{format}-{element}-{operation}.md` | Operation details (Layer 3) - properties table + examples | `word-table-add.md` |
| `command-{cmd}.md` | Command syntax overview | `command-add.md` |
| `command-{cmd}-{format}.md` | Format-specific command reference | `command-add-word.md` |

**Values:**
- `format` = `word`, `excel`, `ppt`
- `operation` = `add`, `set`, `get`

## Recommended Workflow

1. **Inspect** - `command-view-{format}` to view the document
2. **Understand** - `command-get-{format}` to query document structure
3. **Find** - Locate the operation page for the task you need
4. **Execute** - Run the commands
5. **Verify** - `command-validate` to check the result
6. **Flush** - `officecli save <file>` (or `close`) before any non-OfficeCLI program reads the file — see below

## Persistence — flush before another program reads the file

OfficeCLI keeps the document in an in-memory resident for speed. Its own commands (`get`/`view`/`query`/`dump`) route through the resident, so they **always see your latest edits** — within OfficeCLI you never need to save. But a program that opens the file **directly** — python-docx, openpyxl, pandas, Microsoft Word, a renderer, a fresh process — reads the **pre-edit** file until a flush (the change is not lost, just held in memory).

**Rule:** after editing, if anything other than OfficeCLI will read the file, flush first — `officecli save <file>` (keeps the resident, stays fast) or `officecli close <file>` (flush + release). A live resident also auto-flushes shortly after going idle (adaptive 2–10s); for read-after-every-edit pipelines set `OFFICECLI_RESIDENT_FLUSH=each` so mutations land on disk before returning. The full flush model (auto-save / auto-close / save / close, env tuning) is in [open / close → When the file on disk is refreshed](command-open#when-the-file-on-disk-is-refreshed). See also [save](command-save) · [Troubleshooting](troubleshooting).

## Quick Lookup Table

### view - Inspect document content

| Task | Page |
|---|---|
| View Word text / structure / issues | [command-view-word](command-view-word) |
| View Word as HTML (formatting, tables, images, equations, charts) | [command-view-word](command-view-word) |
| View Excel data / formulas / stats | [command-view-excel](command-view-excel) |
| View Excel as HTML (formatting, charts, sheet tabs, frozen panes) | [command-view-excel](command-view-excel) |
| View PPT slides / shapes / issues | [command-view-ppt](command-view-ppt) |
| View PPT as HTML (shapes, charts, 3D, equations) | [command-view-ppt](command-view-ppt) |
| View PPT as SVG (native rendering, no JS) | [command-view-ppt](command-view-ppt) |
| Live preview with auto-refresh (all formats) | [command-watch](command-watch) |

**View modes:** `text`, `annotated`, `outline`, `stats`, `issues`, `html`, `svg` (PPT only)

### get - Read element details

| Task | Page |
|---|---|
| Get Word paragraph / table / style | [command-get-word](command-get-word) |
| Get Excel cell / sheet / range | [command-get-excel](command-get-excel) |
| Get PPT slide / shape / placeholder | [command-get-ppt](command-get-ppt) |
| Extract a Word image to a file (`get --save`, incl. floating shapes) | [word-picture-get](word-picture-get) |

### query - Find elements by selector

| Task | Page |
|---|---|
| Find Word paragraphs by style / runs by font / images without alt | [command-query-word](command-query-word) |
| Find Word footnotes / endnotes | [command-query-word](command-query-word) |
| Find Excel cells by value / formula / type | [command-query-excel](command-query-excel) |
| Find PPT shapes by text / font / pictures without alt | [command-query-ppt](command-query-ppt) |

### add - Create new elements

#### Word

| Task | Page |
|---|---|
| Add paragraph (text, heading, list) | [word-paragraph-add](word-paragraph-add) |
| Add text run with formatting | [word-run-add](word-run-add) |
| Add table | [word-table-add](word-table-add) |
| Add image (inline/floating) | [word-picture-add](word-picture-add) |
| Add chart | [word-chart-add](word-chart-add) |
| Add header / footer | [word-header-footer-add](word-header-footer-add) |
| Add section break | [word-section-add](word-section-add) |
| Add watermark | [word-watermark-add](word-watermark-add) |
| Add bookmark | [word-bookmark-add](word-bookmark-add) |
| Add footnote / endnote | [word-footnote-add](word-footnote-add) |
| Add hyperlink | [word-hyperlink-add](word-hyperlink-add) |
| Add comment | [word-comment-add](word-comment-add) |
| Add table of contents | [word-toc-add](word-toc-add) |
| Add equation (LaTeX) | [word-equation-add](word-equation-add) |
| Add custom style | [word-style-add](word-style-add) |
| Add field (page number, date) | [word-field-add](word-field-add) |
| Add page / column break | [word-break-add](word-break-add) |
| Add content control (SDT) | [word-sdt-add](word-sdt-add) |
| Add form field (text/checkbox/dropdown) | [word-formfield](word-formfield) |

#### Excel

| Task | Page |
|---|---|
| Add sheet | [excel-sheet-add](excel-sheet-add) |
| Add cell with data | [excel-cell-add](excel-cell-add) |
| Add chart | [excel-chart-add](excel-chart-add) |
| Add table (ListObject) | [excel-table-add](excel-table-add) |
| Add data validation | [excel-validation-add](excel-validation-add) |
| Add named range | [excel-namedrange-add](excel-namedrange-add) |
| Add picture / image | [excel-picture-add](excel-picture-add) |
| Add shape / textbox | [excel-shape-add](excel-shape-add) |
| Add comment / note | [excel-comment-add](excel-comment-add) |
| Add conditional formatting (data bar, color scale, icon set) | [excel-conditionalformatting-add](excel-conditionalformatting-add) |
| Add autofilter | [excel-autofilter-add](excel-autofilter-add) |
| Add sparkline (inline mini-chart) | [excel-sparkline-add](excel-sparkline-add) |
| Add pivot table | [excel-pivottable-add](excel-pivottable-add) |
| Import CSV / TSV data | [command-reference](command-reference) |

#### PowerPoint

| Task | Page |
|---|---|
| Add slide | [ppt-slide-add](ppt-slide-add) |
| Add shape / textbox | [ppt-shape-add](ppt-shape-add) |
| Add chart | [ppt-chart-add](ppt-chart-add) |
| Add image | [ppt-picture-add](ppt-picture-add) |
| Add table | [ppt-table-add](ppt-table-add) |
| Add connector line | [ppt-connector-add](ppt-connector-add) |
| Add group | [ppt-group-add](ppt-group-add) |
| Add video / audio | [ppt-video-add](ppt-video-add) |
| Add equation (LaTeX) | [ppt-equation-add](ppt-equation-add) |
| Add speaker notes | [ppt-notes-add](ppt-notes-add) |
| Add slide zoom | [ppt-zoom-add](ppt-zoom-add) |
| Add 3D model (.glb) | [ppt-3dmodel-add](ppt-3dmodel-add) |
| Add text run to shape | [ppt-run-add](ppt-run-add) |
| Add paragraph to shape | [ppt-paragraph-add](ppt-paragraph-add) |

### set - Modify element properties

#### Word

| Task | Page |
|---|---|
| Format paragraph (style, bold, alignment, indent) | [word-paragraph-set](word-paragraph-set) |
| Format run (font, color, underline, strike) | [word-run-set](word-run-set) |
| Format table / row / cell | [word-table-set](word-table-set) |
| Set document metadata / protection | [word-document-set](word-document-set) |
| Accept / reject tracked changes | [word-document-set](word-document-set) |
| Find and replace text | [word-document-set](word-document-set) |
| Fill / update form fields | [word-formfield](word-formfield) |
| Set watermark text / color | [word-watermark-set](word-watermark-set) |
| Set header / footer content | [word-header-footer-set](word-header-footer-set) |
| Set section margins / orientation / columns | [word-section-set](word-section-set) |
| Set bookmark content | [word-bookmark-set](word-bookmark-set) |
| Set hyperlink url / text | [word-reference](word-reference) |
| Modify style definition (font, size, color, borders) | [word-style-set](word-style-set) |
| Modify chart properties | [word-chart-set](word-chart-set) |

#### Excel

| Task | Page |
|---|---|
| Format cell (value, font, fill, border, formula) | [excel-cell-set](excel-cell-set) |
| Merge / unmerge cells | [excel-cell-set](excel-cell-set) |
| Freeze / unfreeze panes | [excel-sheet](excel-sheet) |
| Modify chart properties | [excel-chart-set](excel-chart-set) |
| Modify table properties | [excel-table-set](excel-table-set) |
| Modify named range | [excel-namedrange-set](excel-namedrange-set) |
| Modify picture properties | [excel-picture-set](excel-picture-set) |
| Modify data validation | [excel-validation-set](excel-validation-set) |
| Modify sparkline properties | [excel-sparkline](excel-sparkline) |
| Modify pivot table (rows, cols, values, filters) | [excel-pivottable-set](excel-pivottable-set) |
| Set document properties (title, author) | [excel-reference](excel-reference) |
| Find and replace text | [excel-reference](excel-reference) |
| Column auto-fit | [excel-reference](excel-reference) |
| Toggle gridlines / row-col headers | [excel-reference](excel-reference) |
| Reorder sheets | [excel-reference](excel-reference) |

#### PowerPoint

| Task | Page |
|---|---|
| Set slide background / transition / morph | [ppt-slide-set](ppt-slide-set) |
| Format shape (text, fill, animation, effects) | [ppt-shape-set](ppt-shape-set) |
| Set slide size / document properties | [ppt-presentation-set](ppt-presentation-set) |
| Set picture crop / alt text | [ppt-picture-set](ppt-picture-set) |
| Set theme colors / fonts | [ppt-theme](ppt-theme) |
| Align / distribute shapes on slide | [ppt-slide-set](ppt-slide-set) |
| Modify chart properties | [ppt-chart-set](ppt-chart-set) |
| Modify table / row / cell | [ppt-table-set](ppt-table-set) |
| Set connector line style | [ppt-connector](ppt-connector) |
| Set group position / size | [ppt-group](ppt-group) |
| Set video / audio properties | [ppt-video-set](ppt-video-set) |
| Check morph compatibility | [ppt-morph-check](ppt-morph-check) |
| Change slide layout | [ppt-slide-set](ppt-slide-set) |
| Set default font for presentation | [ppt-presentation-set](ppt-presentation-set) |
| Find and replace text across slides | [ppt-presentation-set](ppt-presentation-set) |
| Modify slide master / layout shapes | [powerpoint-reference](powerpoint-reference) |
| Set equation formula | [powerpoint-reference](powerpoint-reference) |

### Advanced features

| Task | Page |
|---|---|
| Template merge (`{{key}}` placeholders) | [command-merge](command-merge) |
| Import CSV / TSV into Excel | [command-reference](command-reference) |
| Accept / reject Word tracked changes | [word-document-set](word-document-set) |
| Protect Word document (forms, read-only) | [word-document-set](word-document-set) |
| Excel formula evaluator (150+ functions, auto-eval) | [excel-reference](excel-reference) |
| Set document properties (title, author, etc.) | [word-document-set](word-document-set), [excel-reference](excel-reference), [ppt-presentation-set](ppt-presentation-set) |
| Property auto-correction (typo fix) | [command-reference](command-reference) |
| Human-friendly path aliases (paragraph→p, table→tbl) | [word-reference](word-reference) |
| Find and replace text (Word/Excel/PPT) | [word-document-set](word-document-set), [excel-reference](excel-reference), [ppt-presentation-set](ppt-presentation-set) |
| Find and format text (highlight/bold matches, `regex=true`) | [word-document-set](word-document-set), [ppt-presentation-set](ppt-presentation-set) |
| Insert at text position (`--after find:X`) | [command-add](command-add) |
| Stable ID addressing (`@id=`, `@paraId=`, `@name=`) | [word-reference](word-reference), [powerpoint-reference](powerpoint-reference) |
| CJK-aware text overflow check for PPT | [powerpoint-reference](powerpoint-reference) |
| Batch with inline JSON (`--commands '[...]'`) | [command-batch](command-batch) |
| Sheet index addressing (`/[1]`, `/[2]`) | [excel-reference](excel-reference) |
| Chart data from cell range (`dataRange=Sheet1!A1:D5`) | [excel-chart-add](excel-chart-add) |
| Document-level settings (docDefaults, calc, print, show, theme) | [word-document-set](word-document-set), [ppt-presentation-set](ppt-presentation-set) |
| Word HTML preview by page (`--page 1,3,5`) | [command-view-word](command-view-word) |

### remove / move / batch

| Task | Page |
|---|---|
| Remove any element | [command-remove](command-remove) |
| Move / reorder elements | [command-move](command-move) |
| Swap two elements | [command-swap](command-swap) |
| Batch multiple commands | [command-batch](command-batch) |
| Flush changes to disk (keep resident) | [command-save](command-save) |
| Flush + stop resident | [command-open](command-open) |
| Validate document | [command-validate](command-validate) |
| Raw XML for Word | [command-raw-word](command-raw-word) |
| Raw XML for Excel | [command-raw-excel](command-raw-excel) |
| Raw XML for PPT | [command-raw-ppt](command-raw-ppt) |

### AI integration

| Task | Page |
|---|---|
| Built-in MCP server for AI agents | [command-mcp](command-mcp) |
| Install skill definitions for AI tools | [command-skills](command-skills) |
| One-step setup (binary + skills + MCP) | [command-install](command-install) |

### Interactive selection and review (watch-based)

| Task | Page |
|---|---|
| Live browser preview with click/rubber-band selection | [command-watch](command-watch) |
| Query currently-selected elements | [command-get](command-get) |
| Apply properties to selected elements (`set ... selected`) | [command-set](command-set) |
| Attach review annotations (marks with find, color, note, tofix) | [command-mark](command-mark) |
| List/remove marks | [command-mark](command-mark) |

---
*Based on OfficeCLI v1.0.64*
