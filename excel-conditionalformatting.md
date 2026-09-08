# Excel: Conditional Formatting

Conditional formatting rules for dynamic cell styling.

**Path:** `/{SheetName}/cf[N]`

## Operations

- [add](excel-conditionalformatting-add) - Add data bars, color scales, icon sets, and formula-based rules

## get

```bash
officecli get data.xlsx /Sheet1/cf[1]
officecli get data.xlsx /Sheet1/cf[2]
```

## set

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `color` | hex RGB | Update data bar color |
| `minColor` / `midColor` / `maxColor` | hex RGB | Update color scale colors |
| `iconSet` | icon set name | Update icon set |
| `formula` | formula string | Update formula condition |
| `fill` | hex RGB | Update fill color |
| `font.color` | hex RGB | Update font color |

```bash
officecli set data.xlsx /Sheet1/cf[1] --prop color=FF6600
officecli set data.xlsx /Sheet1/cf[2] --prop minColor=FFFFFF --prop maxColor=FF0000
```

## remove

```bash
officecli remove data.xlsx /Sheet1/cf[1]
```

---
*Based on OfficeCLI v1.0.64*
