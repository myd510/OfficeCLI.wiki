# Excel: Picture

Embedded images in worksheets.

**Path:** `/{SheetName}/picture[N]`

## Operations

- [add](excel-picture-add) - Add an embedded image
- [set](excel-picture-set) - Modify picture position, size, and alt text

## get

```bash
officecli get data.xlsx /Sheet1/picture[1]
officecli get data.xlsx /Sheet1/picture[2]
```

## remove

```bash
officecli remove data.xlsx /Sheet1/picture[1]
```

---
*Based on OfficeCLI v1.0.64*
