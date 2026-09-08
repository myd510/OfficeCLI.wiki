# move

Move an element to a new position or parent.

## Synopsis

```
officecli move <file> <path> [--to <parent>] [--index N]
officecli move <file> <path> [--after <anchor>] [--before <anchor>]
```

## Description

Moves the element at the specified path to a new location. You can reorder within the current parent (using `--index` alone) or move to a different parent (using `--to`). Returns the new path of the moved element.

## Arguments

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `file` | FileInfo | Yes | - | Office document path |
| `path` | string | Yes | - | DOM path of the element to move |

## Options

| Name | Type | Required | Default | Description |
|------|------|:--------:|---------|-------------|
| `--to` | string | No | current parent | Target parent path. If omitted, reorders within the current parent. |
| `--index` | int | No | append to end | Insert position (0-based). If omitted, appends to end. |
| `--after` | string | No | - | Move after element path or `find:text`. Auto-infers `--to` from anchor path. |
| `--before` | string | No | - | Move before element path or `find:text`. Auto-infers `--to` from anchor path. |

## Examples

```bash
# Move paragraph 5 to the beginning of the document
officecli move report.docx /body/p[5] --index 0

# Move paragraph 3 to position 1 (second position)
officecli move report.docx /body/p[3] --index 1

# Move a paragraph to the end (default when no --index)
officecli move report.docx /body/p[2]

# Move a shape from slide 1 to slide 2
officecli move slides.pptx /slide[1]/shape[3] --to /slide[2]

# Move a shape to a specific position on the target slide
officecli move slides.pptx /slide[1]/shape[3] --to /slide[2] --index 0

# Reorder slides
officecli move slides.pptx /slide[3] --index 0

# Move a table row
officecli move report.docx /body/tbl[1]/tr[3] --index 0

# Move shape after another shape (auto-infers target slide)
officecli move slides.pptx /slide[1]/shape[3] --after /slide[2]/shape[1]

# Move paragraph before another paragraph
officecli move report.docx /body/p[5] --before /body/p[2]

# Reorder Excel sheets using --after/--before
officecli move data.xlsx /Sheet3 --after /Sheet1
officecli move data.xlsx /Summary --before /Sheet1
```

## Notes

- For Word documents, the move index is 0-based to match CLI convention.
- The `--index` parameter is 0-based (array convention), unlike path indices which are 1-based.
- Moving an element preserves all its properties and children.

## See Also

- [Word](word-reference) / [Excel](excel-reference) / [PPT](powerpoint-reference) - Format references
- [add](command-add) - Add elements
- [remove](command-remove) - Remove elements

---
*Based on OfficeCLI v1.0.64*
