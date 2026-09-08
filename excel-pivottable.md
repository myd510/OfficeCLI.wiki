# Excel: Pivot Table

Pivot table operations.

**Path:** `/{SheetName}/pivottable[N]`

## Operations

- [add](excel-pivottable-add) - Create pivot tables
- [set](excel-pivottable-set) - Modify field layout, aggregation, display, styling
- [get](excel-pivottable-get) - Returned attributes

## query

Selector: `pivottable`, `pivot`. Supports `:contains()` on name.

```bash
officecli query data.xlsx "pivottable"
officecli query data.xlsx 'pivot:contains("Sales")'
```

## remove

```bash
officecli remove data.xlsx /Sheet1/pivottable[1]
```

---
*Based on OfficeCLI v1.0.64*
