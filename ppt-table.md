# PowerPoint: Table

Tables with rows and cells on slides.

**Path:** `/slide[N]/table[M]`

## Operations

- [get](ppt-table-get) - Returned attributes and output format

- [add](ppt-table-add) - Create tables and add rows
- [set](ppt-table-set) - Modify table style, row height, cell text and formatting

## get

```bash
officecli get slides.pptx /slide[1]/table[1]
officecli get slides.pptx /slide[1]/table[1] --depth 3
```

## query

```bash
officecli query slides.pptx "table"
```

## remove

```bash
# Remove table
officecli remove slides.pptx /slide[1]/table[1]

# Remove row
officecli remove slides.pptx /slide[1]/table[1]/tr[3]
```

---
*Based on OfficeCLI v1.0.64*
