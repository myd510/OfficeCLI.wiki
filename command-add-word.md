# add - Word (.docx)

Addable element types in Word documents.

## Element Types

| Type | Aliases | Parent | Reference |
|------|---------|--------|-----------|
| `paragraph` | `p` | `/body`, headers, cells | [Word-Paragraph-Add](word-paragraph-add) |
| `run` | `r` | `/body/p[N]` | [Word-Run-Add](word-run-add) |
| `table` | `tbl` | `/body` | [Word-Table-Add](word-table-add) |
| `row` | `tr` | `/body/tbl[N]` | [Word-Table-Add](word-table-add) |
| `cell` | `tc` | `/body/tbl[N]/tr[M]` | [Word-Table-Add](word-table-add) |
| `picture` | `image`, `img` | `/body`, `/body/p[N]` | [Word-Picture-Add](word-picture-add) |
| `chart` | - | `/body` | [Word-Chart-Add](word-chart-add) |
| `equation` | `formula`, `math` | `/body`, `/body/p[N]` | [Word-Equation-Add](word-equation-add) |
| `hyperlink` | `link` | `/body/p[N]` | [Word-Hyperlink-Add](word-hyperlink-add) |
| `comment` | - | `/body/p[N]` | [Word-Comment-Add](word-comment-add) |
| `bookmark` | - | `/body/p[N]` | [Word-Bookmark-Add](word-bookmark-add) |
| `section` | `sectionBreak` | `/body` | [Word-Section-Add](word-section-add) |
| `footnote` | - | `/body/p[N]` | [Word-Footnote-Add](word-footnote-add) |
| `endnote` | - | `/body/p[N]` | [Word-Footnote-Add](word-footnote-add) |
| `toc` | `tableOfContents` | `/body` | [Word-TOC-Add](word-toc-add) |
| `header` | - | `/` | [Word-Header-Footer-Add](word-header-footer-add) |
| `footer` | - | `/` | [Word-Header-Footer-Add](word-header-footer-add) |
| `watermark` | - | `/` | [Word-Watermark-Add](word-watermark-add) |
| `style` | - | `/styles` | [Word-Style-Add](word-style-add) |
| `field` | `pagenum`, `pagenumber`, `numpages`, `date` | `/body/p[N]`, `/body` | [Word-Field-Add](word-field-add) |
| `pagebreak`/`break` | `columnbreak` | `/body/p[N]`, `/body` | [Word-Break-Add](word-break-add) |
| `sdt` | `contentcontrol` | `/body`, `/body/p[N]` | [Word-SDT-Add](word-sdt-add) |
| `formfield` | `ff` | `/body` | [Word-FormField](word-formfield) |
| `ole` | `oleobject`, `embed`, `embeddedobject` | `/body`, `/body/p[N]` | [Word-OLE-Add](#ole--embedded-object) |

## OLE / Embedded Object

Embed an Office (or other OLE-compatible) document as an object inside the Word
document. The embedded source file is copied into the package; Word will render
it either inline via an image preview or as a clickable icon.

| Property | Required | Description |
|----------|----------|-------------|
| `src` | yes | Path to the file to embed (`.docx`, `.xlsx`, `.pptx`, `.pdf`, etc.). Alias: `path`. |
| `progId` | no | OLE ProgID (e.g. `Word.Document.12`, `Excel.Sheet.12`, `Package`). Auto-detected from `src` extension when omitted. |
| `width` | no | Display width as unit-qualified size (`6cm`, `2in`, `160pt`) or raw EMU. |
| `height` | no | Display height as unit-qualified size (`4cm`, `1.5in`, `120pt`) or raw EMU. |
| `display` | no | `content` (default, shows live preview) or `icon` (shows an icon + filename). |
| `icon` | no | Path to a custom icon image (only meaningful with `display=icon`). |
| `name` | no | Display name shown under the icon. |

### Examples

```bash
# Embed an Excel workbook inline at default size
officecli add doc.docx /body --type ole --prop src=sales.xlsx

# Embed a PowerPoint deck at 6cm × 4cm
officecli add doc.docx /body --type ole --prop src=deck.pptx --prop width=6cm --prop height=4cm

# Embed a PDF as an icon with a custom label
officecli add doc.docx /body --type ole --prop src=report.pdf --prop display=icon --prop name="Q3 Report"
```

## Position by DOM Path

Use `--after` or `--before` with a DOM path to insert relative to a sibling:

```bash
# Insert a paragraph after the 2nd paragraph
officecli add doc.docx /body --type paragraph --after /body/p[2] --prop text="Inserted"

# Insert a paragraph before the first table
officecli add doc.docx /body --type paragraph --before /body/tbl[1] --prop text="Table intro"
```

## Text-Anchored Insert with `--after find:X` / `--before find:X`

Insert elements at a text-matched position within a paragraph. Use `--after find:X` or `--before find:X` to locate the insertion point by matching text content.

- **Inline types** (`run`, `image`, `hyperlink`, `bookmark`, `field`) are inserted within the paragraph, adjacent to the matched text.
- **Block types** (`table`, `paragraph`, `section`, `break`) cause the paragraph to split at the match point; the new block element is inserted between the resulting halves.
- Add `--prop regex=true` for regex matching.

### Examples

```bash
# Insert a run after the text "weather" in paragraph 1
officecli add doc.docx '/body/p[1]' --type run --after find:weather --prop "text= (sunny)"

# Insert a run before the text "weather"
officecli add doc.docx '/body/p[1]' --type run --before find:weather --prop "text=["

# Insert a table after a sentence (splits the paragraph)
officecli add doc.docx '/body/p[1]' --type table --after "find:first sentence." --prop rows=2 --prop cols=2

# Regex: insert after the first number sequence
officecli add doc.docx '/body/p[1]' --type run --after 'find:\d+' --prop regex=true --prop "text= (new high)"
```

## See Also

- [add](command-add) - Command syntax
- [Word Reference](word-reference) - All Word elements

---
*Based on OfficeCLI v1.0.64*
