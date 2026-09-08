# Word: Bookmark - set

Rename a bookmark or replace its content.

**Path:** `/bookmark[Name]`

## Properties

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `name` | text | Rename |
| `text` | text | Replace content |

## Examples

```bash
officecli set report.docx "/bookmark[Introduction]" --prop text="Updated introduction"
```

---
*Based on OfficeCLI v1.0.64*
