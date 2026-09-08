# Excel: AutoFilter - add

Add an autofilter for column-based data filtering.

**Path:** `/{SheetName}`

## Properties

| Property | Default | Description |
|----------|---------|-------------|
| `range` | *(required)* | Filter range (e.g., `A1:D100`). Must parse as a valid cell range; malformed values are rejected at add. |
| `criteria0` | *(none)* | Column 0 filter criterion. Use dotted key: `--prop criteria0.OP=VAL`. OP ∈ equals/notEquals/contains/doesNotContain/beginsWith/endsWith/gt/gte/lt/lte/between/notBetween/top/topPercent/bottom/bottomPercent/blanks/nonBlanks/values/dynamic. Use `criteria1`, `criteria2`, … for additional columns (0-based offset from the filter range). Add-time only — Set accepts only `range`, and Get does not surface stored criteria back today. |

## Examples

```bash
officecli add data.xlsx /Sheet1 --type autofilter --prop range=A1:D100
officecli add data.xlsx /Sheet1 --type autofilter --prop range=A1:F1
```

---
*Based on OfficeCLI v1.0.64*
