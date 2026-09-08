# Word: Run (Text Segment)

Inline text segment within a paragraph, carrying its own character formatting.

**Path:** `/body/p[N]/r[M]`

## Operations

- [get](word-run-get) - Returned attributes and output format

- [add](word-run-add) - Add formatted text segments to paragraphs
- [set](word-run-set) - Modify run formatting and content

## get

```bash
officecli get report.docx /body/p[1]/r[1]
```

## query

Selector: `run`, `r` (child selector only, use with `>`)

| Attribute | Description |
|-----------|-------------|
| `font` | Font name |
| `size` | Font size |
| `bold` | Boolean |
| `italic` | Boolean |

```bash
officecli query report.docx "p[alignment=center] > r[bold=true]"
officecli query report.docx 'r:contains("error")'
officecli query report.docx "r[font=Arial]"
```

## remove

```bash
officecli remove report.docx /body/p[1]/r[2]
```

---
*Based on OfficeCLI v1.0.64*
