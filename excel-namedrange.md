# Excel: Named Range

Named ranges (defined names) for referencing cells and ranges by name.

**Path:** `/namedrange[N]` or `/namedrange[Name]`

## Operations

- [get](excel-namedrange-get) - Returned attributes and output format

- [add](excel-namedrange-add) - Add a named range to the workbook
- [set](excel-namedrange-set) - Modify an existing named range

## get

```bash
officecli get data.xlsx /namedrange[TaxRate]
officecli get data.xlsx /namedrange[1]
```

## remove

```bash
officecli remove data.xlsx /namedrange[TaxRate]
officecli remove data.xlsx /namedrange[1]
```

---
*Based on OfficeCLI v1.0.64*
