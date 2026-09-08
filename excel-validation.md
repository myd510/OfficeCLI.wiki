# Excel: Data Validation

Data validation rules for cells and ranges.

**Path:** `/{SheetName}/validation[N]`

## Operations

- [get](excel-validation-get) - Returned attributes and output format

- [add](excel-validation-add) - Add validation rules (list, number, date, etc.)
- [set](excel-validation-set) - Modify existing validation rules

## get

```bash
officecli get data.xlsx /Sheet1/validation[1]
officecli get data.xlsx /Sheet1/validation[2]
```

## remove

```bash
officecli remove data.xlsx /Sheet1/validation[1]
```

---
*Based on OfficeCLI v1.0.64*
