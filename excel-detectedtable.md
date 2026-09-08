# Excel: Detected Table

A read-only synthetic node for a header-row block heuristically detected in unstructured cells (not a real ListObject), surfaced in `query` / outline results and used to resolve `row[ColumnName op value]` predicates.

**Path:** `/SheetName/A1:C10`

## Operations

- get - Read the detected block's attributes (read-only)

This node is never created, set, or removed via the CLI. To turn a detected block into a real table, use [`add table`](excel-table-add).

## get Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `source` | string | always `header-sniff` — marks the node as a heuristically-detected block rather than a ListObject. |
| `stable` | bool | always false — a detected block's boundaries may shift as surrounding cells change (a real ListObject has a fixed ref). |
| `ref` | string | A1 range of the whole detected block including the header row. |
| `columns` | string | comma-separated detected header names (used to resolve `row[ColumnName op value]` predicates). |
| `dataRange` | string | A1 range of the data body only (header row excluded). |

## Examples

```bash
# Surface detected tables via a table-selector query
officecli query data.xlsx "detectedtable"

# Read attributes of a detected block by its range
officecli get data.xlsx /Sheet1/A1:C10 --type detectedtable

# Use the detected columns to resolve a row predicate
officecli query data.xlsx "row[Region = West]"
```

## Notes

- A detected table is a synthetic node, not a real `ListObject`. It is not independently addressable, creatable, or settable.
- It appears as a `Type=detectedtable` node inside `query <table-selector>` and outline results.
- Its detected header names back `row[ColumnName op value]` predicate resolution.
- `stable` is always false because the block's boundaries can shift as cells change.
- To make a detected block into a real table, use `add table`.

## See Also

- [Table](excel-table) - Real ListObject tables (creatable / settable)
- [Pivot Table](excel-pivottable) - Pivot table element
- [Excel Reference](excel-reference) - All Excel elements

---
*Based on OfficeCLI v1.0.119*
