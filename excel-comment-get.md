# Excel: Comment - get

Get cell comment properties.

**Path:** `/{SheetName}/comment[N]`

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `ref` | string | Cell reference (e.g., `A1`) |
| `author` | string | Author name |
| `anchoredTo` | string | Full path to anchored cell (e.g., `/Sheet1/A1`) |
| `text` | string | Comment text content |

## Examples

```bash
officecli get data.xlsx /Sheet1/comment[1]
officecli get data.xlsx /Sheet1/comment[1] --json
```

## See Also

- [Comment add](excel-comment-add) - Add comments
- [Comment set](excel-comment-set) - Modify comments

---
*Based on OfficeCLI v1.0.64*
