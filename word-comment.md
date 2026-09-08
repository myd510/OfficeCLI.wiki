# Word: Comment

Review comment attached to a paragraph or run.

**Path:** (attached to paragraphs or runs)

## Operations

- [add](word-comment-add) - Add review comments

## Get attributes (read-only)

| Attribute | Description |
|-----------|-------------|
| `anchoredTo` | Path of the paragraph or run the comment is anchored to (resolved from `CommentRangeStart`). |

## query

```bash
officecli query report.docx "comment"
```

---
*Based on OfficeCLI v1.0.64*
