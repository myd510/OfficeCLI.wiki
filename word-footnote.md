# Word: Footnote and Endnote

Reference notes appearing at the bottom of a page (footnote) or end of the document (endnote).

**Path:** `/footnote[N]`, `/endnote[N]`

## Operations

- [add](word-footnote-add) - Add footnotes and endnotes

## get

```bash
officecli get report.docx /footnote[1]
officecli get report.docx /endnote[1]
```

## set

```bash
officecli set report.docx /footnote[1] --prop text="Updated footnote text"
```

## remove

```bash
officecli remove report.docx /footnote[1]
```

---
*Based on OfficeCLI v1.0.64*
