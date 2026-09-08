# Word: Bookmark

Named anchor marking a location or range of text in the document.

**Path:** `/bookmark[Name]`

## Operations

- [add](word-bookmark-add) - Add bookmarks
- [set](word-bookmark-set) - Rename or replace bookmark content

## get

```bash
officecli get report.docx "/bookmark[Introduction]"
```

## query

```bash
officecli query report.docx "bookmark"
```

## remove

```bash
officecli remove report.docx "/bookmark[Introduction]"
```

---
*Based on OfficeCLI v1.0.64*
