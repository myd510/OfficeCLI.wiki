# Excel: AutoFilter

AutoFilter for column-based data filtering.

**Path:** `/{SheetName}/autofilter`

## Operations

- [add](excel-autofilter-add) - Add an autofilter to a sheet

## set

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `range` | cell range | Update filter range (Set currently accepts only `range`). |

```bash
officecli set data.xlsx /Sheet1/autofilter --prop range=A1:G100
```

---
*Based on OfficeCLI v1.0.64*
