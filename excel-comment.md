# Excel: Comment

Cell comments and notes.

**Path:** `/{SheetName}/comment[N]`

## Operations

- [add](excel-comment-add) - Add a comment to a cell

## get

```bash
officecli get data.xlsx /Sheet1/comment[1]
officecli get data.xlsx /Sheet1/comment[2]
```

## set

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `text` | string | Update comment text |
| `author` | string | Update author name |

```bash
officecli set data.xlsx /Sheet1/comment[1] --prop text="Updated comment text"
officecli set data.xlsx /Sheet1/comment[1] --prop author="Bob"
```

## query

```bash
officecli query data.xlsx "/Sheet1/comment[*]"
officecli query data.xlsx "/Sheet1/comment[author=Alice]"
```

## remove

```bash
officecli remove data.xlsx /Sheet1/comment[1]
```

---
*Based on OfficeCLI v1.0.64*
