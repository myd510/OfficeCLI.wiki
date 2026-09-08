# Word: Field

Document fields (page numbers, dates, mail merge, cross-references, sequences, conditionals, etc.).

**Path:** inline within paragraphs

## Operations

- [add](word-field-add) - Insert fields

## query

Selector: `field`. Supports `:contains()` on instruction and `[fieldType=page]`.

```bash
officecli query report.docx "field"
officecli query report.docx "field[fieldType=page]"
```

---
*Based on OfficeCLI v1.0.64*
