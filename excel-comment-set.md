# Excel: Comment - set

Modify an existing cell comment.

**Path:** `/{SheetName}/comment[N]`

## Properties

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `text` | string | Comment text content |
| `author` | string | Author name |

## Examples

```bash
officecli set data.xlsx /Sheet1/comment[1] --prop text="Updated note"
officecli set data.xlsx /Sheet1/comment[1] --prop author="Jane"
```

## See Also

- [Comment add](excel-comment-add) - Add comments
- [Comment get](excel-comment-get) - Read comments

---
*Based on OfficeCLI v1.0.64*
