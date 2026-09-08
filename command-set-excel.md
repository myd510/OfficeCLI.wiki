# set - Excel (.xlsx)

Settable elements in Excel documents.

## Elements

| Element | Path | Reference |
|---------|------|-----------|
| Workbook Root | `/` | [Excel-Workbook-Set](excel-workbook-set) |
| Cell / Row / Column / Range | `/{Sheet}/A1` | [Excel-Cell-Set](excel-cell-set) |
| Sheet | `/{SheetName}` | [Excel-Sheet](excel-sheet) |
| Validation | `/{Sheet}/validation[N]` | [Excel-Validation-Set](excel-validation-set) |
| Table | `/{Sheet}/table[N]` | [Excel-Table-Set](excel-table-set) |
| Comment | `/{Sheet}/comment[N]` | [Excel-Comment](excel-comment) |
| Named Range | `/namedrange[N]` | [Excel-NamedRange-Set](excel-namedrange-set) |
| Picture | `/{Sheet}/picture[N]` | [Excel-Picture-Set](excel-picture-set) |
| Chart | `/{Sheet}/chart[N]` | [Excel-Chart-Set](excel-chart-set) |
| Conditional Formatting | `/{Sheet}/cf[N]` | [Excel-ConditionalFormatting](excel-conditionalformatting) |
| AutoFilter | `/{Sheet}/autofilter` | [Excel-AutoFilter](excel-autofilter) |
| Sparkline | `/{Sheet}/sparkline[N]` | [Excel-Sparkline](excel-sparkline) |
| Pivot Table | `/{Sheet}/pivottable[N]` | [Excel-PivotTable-Set](excel-pivottable-set) |

## See Also

- [set](command-set) - Command syntax
- [Excel Reference](excel-reference) - All Excel elements

---
*Based on OfficeCLI v1.0.64*
