# OfficeCLI Wiki

OfficeCLI is a command-line tool for reading, creating, and modifying Office documents (`.docx`, `.xlsx`, `.pptx`) using a DOM-like path system.

## Quick Navigation

### By Format

| Format | Reference | Elements |
|--------|-----------|----------|
| Word (.docx) | [Word Reference](word-reference) | [Document](word-document), [Paragraph](word-paragraph), [Run](word-run), [Table](word-table), [Picture](word-picture), [Picture get](word-picture-get), [Shape](word-shape), [Textbox](word-textbox), [Chart](word-chart), [Header/Footer](word-header-footer), [Section](word-section), [Watermark](word-watermark), [Bookmark](word-bookmark), [Footnote/Endnote](word-footnote), [Hyperlink](word-hyperlink), [Comment](word-comment), [TOC](word-toc), [Equation](word-equation), [Style](word-style), [Numbering](word-numbering), [Field](word-field), [SDT](word-sdt), [Form Field](word-formfield), [OLE Object](word-ole), [Revision](word-revision), [Diagram (mermaid)](diagram), [Chart Axis](word-chart-axis), [Chart Series](word-chart-series), [Positional Tab](word-ptab) |
| Excel (.xlsx) | [Excel Reference](excel-reference) | [Cell](excel-cell), [Formula Functions](excel-formula-functions), [Sheet](excel-sheet), [Sort](excel-sort), [Chart](excel-chart), [Table](excel-table), [Validation](excel-validation), [Comment](excel-comment), [Named Range](excel-namedrange), [Picture](excel-picture), [Shape](excel-shape), [Conditional Formatting](excel-conditionalformatting), [AutoFilter](excel-autofilter), [Sparkline](excel-sparkline), [Pivot Table](excel-pivottable), [Slicer](excel-slicer), [OLE Object](excel-ole), [Chart Axis](excel-chart-axis), [Chart Series](excel-chart-series), [Page Break](excel-pagebreak), [Detected Table](excel-detectedtable), [Row](excel-row), [Column](excel-column) |
| PowerPoint (.pptx) | [PowerPoint Reference](powerpoint-reference) | [Slide](ppt-slide), [Shape](ppt-shape), [Chart](ppt-chart), [Table](ppt-table), [Picture](ppt-picture), [Connector](ppt-connector), [Group](ppt-group), [Video/Audio](ppt-video), [Equation](ppt-equation), [Diagram (mermaid)](diagram), [Notes](ppt-notes), [Comment](ppt-comment), [Zoom](ppt-zoom), [3D Model](ppt-3dmodel), [Theme](ppt-theme), [OLE Object](ppt-ole), [Modern Comment](ppt-moderncomment), [Animation](ppt-animation) |

### By Command

| Command | Word | Excel | PowerPoint |
|---------|------|-------|------------|
| [view](command-view) | [Word](command-view-word) | [Excel](command-view-excel) | [PPT](command-view-ppt) |
| [get](command-get) | [Word](command-get-word) | [Excel](command-get-excel) | [PPT](command-get-ppt) |
| [query](command-query) | [Word](command-query-word) | [Excel](command-query-excel) | [PPT](command-query-ppt) |
| [add](command-add) | [Word](command-add-word) | [Excel](command-add-excel) | [PPT](command-add-ppt) |
| [set](command-set) | [Word](command-set-word) | [Excel](command-set-excel) | [PPT](command-set-ppt) |
| [raw / raw-set](command-raw) | [Word](command-raw-word) | [Excel](command-raw-excel) | [PPT](command-raw-ppt) |

| Command | Description |
|---------|-------------|
| [create](command-create) | Create a blank document |
| [open / close](command-open) | Resident mode for fast workflows |
| [remove](command-remove) | Remove elements |
| [move](command-move) | Move elements |
| [swap](command-swap) | Swap two elements' positions |
| [validate](command-validate) | Validate against OpenXML schema |
| [batch](command-batch) | Execute multiple commands in one pass |
| [dump](command-dump) | Serialize document → replayable batch JSON (docx; round-trip mechanism) |
| [refresh](command-refresh) | Recalculate TOC page numbers / PAGE / cross-refs (docx; Word backend on Windows, headless-HTML fallback) |
| [plugins](command-plugins) | Manage installed plugins (`list`, `info`, `lint`) — extend OfficeCLI to `.doc`, `.hwpx`, `.pdf` export, etc. |
| [watch / unwatch](command-watch) | Live HTML preview with auto-refresh (PPT, Word, Excel) |
| [mark / unmark / get-marks](command-mark) | Review annotations on document elements |
| [goto](command-goto) | Push scroll target to watching browser(s) (paragraph / table / row / cell / slide) |
| [mcp](command-mcp) | Built-in MCP server for AI agent integration |
| [merge](command-merge) | Template merge with `{{key}}` placeholders |
| [skills](command-skills) | Install skill definitions for AI agent clients |
| [install](command-install) | One-step setup: binary + skills + MCP |

### Guides

- [Agent Guide](agent-guide) - How to navigate this wiki (start here)
- [i18n & RTL](i18n) - Multilingual documents, per-script fonts, right-to-left layout (Arabic/Hebrew/Thai/CJK)
- [Examples](examples) - Real-world examples from the examples/ directory (formulas, charts, animations, tables)
- [Use Cases](use-cases) - Conversational walkthroughs: real user goals, full dialogue, exact commands
- [Workflows](workflows) - End-to-end recipes (create report, spreadsheet, presentation)
- [Troubleshooting](troubleshooting) - Common errors and solutions
- [Command Reference](command-reference) - Global options, operating modes, units, conventions
- [Version](version) - Wiki version and source mapping ([JSON](version.json))

---
*Based on OfficeCLI v1.0.64*
