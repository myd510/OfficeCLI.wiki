# add - Excel (.xlsx)

Addable element types in Excel documents.

## Element Types

| Type | Aliases | Parent | Reference |
|------|---------|--------|-----------|
| `sheet` | - | `/` | [Excel-Sheet-Add](excel-sheet-add) |
| `cell` | - | `/{SheetName}` | [Excel-Cell-Add](excel-cell-add) |
| `row` | - | `/{SheetName}` | [Excel-Cell-Add](excel-cell-add) |
| `col` | `column` | `/{SheetName}` | [Excel-Cell-Add](excel-cell-add) |
| `validation` | `datavalidation` | `/{SheetName}` | [Excel-Validation-Add](excel-validation-add) |
| `table` | `listobject` | `/{SheetName}` | [Excel-Table-Add](excel-table-add) |
| `comment` | `note` | `/{SheetName}` | [Excel-Comment-Add](excel-comment-add) |
| `namedrange` | `definedname` | `/` | [Excel-NamedRange-Add](excel-namedrange-add) |
| `picture` | `image` | `/{SheetName}` | [Excel-Picture-Add](excel-picture-add) |
| `chart` | - | `/{SheetName}` | [Excel-Chart-Add](excel-chart-add) |
| `databar` | `conditionalformatting` | `/{SheetName}` | [Excel-ConditionalFormatting-Add](excel-conditionalformatting-add) |
| `colorscale` | - | `/{SheetName}` | [Excel-ConditionalFormatting-Add](excel-conditionalformatting-add) |
| `iconset` | - | `/{SheetName}` | [Excel-ConditionalFormatting-Add](excel-conditionalformatting-add) |
| `formulacf` | - | `/{SheetName}` | [Excel-ConditionalFormatting-Add](excel-conditionalformatting-add) |
| `autofilter` | - | `/{SheetName}` | [Excel-AutoFilter-Add](excel-autofilter-add) |
| `pivottable` | `pivot` | `/{SheetName}` | [Excel-PivotTable-Add](excel-pivottable-add) |
| `shape` | - | `/{SheetName}` | [Excel-Shape-Add](excel-shape-add) |
| `textbox` | - | `/{SheetName}` | [Excel-Shape-Add](excel-shape-add) |
| `sparkline` | - | `/{SheetName}` | [Excel-Sparkline-Add](excel-sparkline-add) |
| `csv` | `tsv` | `/{SheetName}` | Import CSV/TSV data (see [Command Reference](command-reference)) |
| `ole` | `oleobject`, `embed`, `embeddedobject` | `/{SheetName}` | [Excel-OLE-Add](#ole--embedded-object) |

## OLE / Embedded Object

Embed an Office (or other OLE-compatible) document as an object inside the
worksheet. Excel anchors the object to a cell range.

| Property | Required | Description |
|----------|----------|-------------|
| `src` | yes | Path to the file to embed (`.docx`, `.xlsx`, `.pptx`, `.pdf`, etc.). Alias: `path`. |
| `progId` | no | OLE ProgID (e.g. `Word.Document.12`, `Excel.Sheet.12`, `Package`). Auto-detected from `src` extension when omitted. |
| `width` | no | Display width as unit-qualified size (`6cm`, `2in`, `160pt`) or raw EMU. |
| `height` | no | Display height as unit-qualified size (`4cm`, `1.5in`, `120pt`) or raw EMU. |
| `icon` | no | Path to a custom icon image used when the object is rendered as an icon. |
| `anchor` | no | Cell range (`B2:E6`) or single cell (`B2`). When provided, `width`/`height` in the same call are ignored (anchor defines the full rectangle). |
| `x`, `y` | no | Alternative to `anchor` — 0-based column/row index for the top-left anchor cell. |

Note: Excel OLE objects do not accept the `display` property (Excel always
renders worksheet OLE as an icon) or the `name` property (the SpreadsheetML
`x:oleObject` schema has no Name attribute). Both will throw if passed.

### Examples

```bash
# Embed a Word document at cell A1 with default size
officecli add book.xlsx /Sheet1/A1 --type ole --prop src=memo.docx

# Embed a PowerPoint deck at 6cm × 4cm
officecli add book.xlsx /Sheet1/B2 --type ole --prop src=deck.pptx --prop width=6cm --prop height=4cm

# Embed a PDF anchored to a specific cell range
officecli add book.xlsx /Sheet1/A1 --type ole --prop src=report.pdf --prop anchor=D4:H12
```

## See Also

- [add](command-add) - Command syntax
- [Excel OLE Object](excel-ole) - Full set/get/query reference for Excel OLE
- [Excel Reference](excel-reference) - All Excel elements

---
*Based on OfficeCLI v1.0.64*
