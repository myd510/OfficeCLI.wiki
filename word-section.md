# Word: Section

Section break controlling page layout, orientation, and margins for a range of content.

**Path:** `/section[N]`

## Operations

- [add](word-section-add) - Add section breaks
- [set](word-section-set) - Modify section layout and margins

## get

Returns: `type`, `pageWidth`, `pageHeight`, `orientation`, `marginTop`, `marginBottom`, `marginLeft`, `marginRight`, `columns`, `columnSpace`, `equalWidth`, `separator`, `colWidths`, `colSpaces`

```bash
officecli get report.docx /section[1]
```

---
*Based on OfficeCLI v1.0.64*
