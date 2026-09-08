# set - Word (.docx)

Settable elements in Word documents.

## Elements

| Element | Path | Reference |
|---------|------|-----------|
| Document Root | `/` | [Word-Document-Set](word-document-set) |
| Paragraph | `/body/p[N]` | [Word-Paragraph-Set](word-paragraph-set) |
| Run | `/body/p[N]/r[M]` | [Word-Run-Set](word-run-set) |
| Table / Row / Cell | `/body/tbl[N]` | [Word-Table-Set](word-table-set) |
| Header / Footer | `/header[N]`, `/footer[N]` | [Word-Header-Footer-Set](word-header-footer-set) |
| Watermark | `/watermark` | [Word-Watermark-Set](word-watermark-set) |
| Section | `/section[N]` | [Word-Section-Set](word-section-set) |
| Bookmark | `/bookmark[Name]` | [Word-Bookmark-Set](word-bookmark-set) |
| Footnote / Endnote | `/footnote[N]`, `/endnote[N]` | [Word-Footnote](word-footnote) |
| TOC | `/toc[N]` | [Word-TOC](word-toc) |
| Style | `/styles/{StyleId}` | [Word-Style-Set](word-style-set) |
| Chart | `/chart[N]` | [Word-Chart-Set](word-chart-set) |

## Find & Format / Find & Replace

Use `find=` to locate text within a document and apply formatting or replace it. The matching text is automatically split into its own run(s) so formatting applies precisely.

**Path** controls the search scope — use `/` for the whole document, or a specific path like `/body/p[1]` to narrow the search.

### Properties

| Property | Description |
|----------|-------------|
| `find` | Text to match. Add `regex=true` prop for regex (e.g. `find=\d+%` with `--prop regex=true`) |
| `replace` | Replacement text. Omit to format in-place without replacing |
| All run-level props | `bold`, `italic`, `color`, `highlight`, `underline`, `strike`, `font`, `size`, `charSpacing`, `shading`, `superscript`, `subscript`, `caps`, `smallCaps`, `vanish` — applied to matched runs |

### Examples

```bash
# Highlight all occurrences of "weather" in paragraph 1
officecli set doc.docx '/body/p[1]' --prop find=weather --prop highlight=yellow

# Color all percentage values red (regex)
officecli set doc.docx / --prop 'find=\d+%' --prop regex=true --prop color=red

# Simple find & replace across the whole document
officecli set doc.docx / --prop find=旧 --prop replace=新

# Find & replace with formatting
officecli set doc.docx '/body/p[1]' --prop find=TODO --prop replace=DONE --prop bold=true
```

## See Also

- [set](command-set) - Command syntax
- [Word Reference](word-reference) - All Word elements

---
*Based on OfficeCLI v1.0.64*
