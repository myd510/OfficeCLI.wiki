# Word: Picture - get

Returned attributes when getting a picture node, and how to extract the backing image file.

**Path:** `/body/p[N]/r[M]` — a picture is not a standalone element; it is a run that carries `<w:drawing>`. On read those runs are typed `picture` and reported at the run path.

## Returned Attributes

| Key | Type | Description |
|-----|------|-------------|
| `relId` | string | Relationship id of the backing image part |
| `alt` | string | Alt text description |
| `width` | length | Display width (cm) |
| `height` | length | Display height (cm) |

## Extract the image binary

`get --save` writes the backing image part straight to disk. There is no separate export command.

```bash
officecli query report.docx picture --json | jq -r '.data.results[].path'
officecli get report.docx '/body/p[3]/r[1]' --save out.png
```

A successful save adds `savedTo`, `savedBytes`, and `savedContentType` to the node.

## ⚠️ `query picture` misses images inside floating shapes

`query picture` only matches runs whose **direct** child is `<w:drawing>`. Images nested inside a floating shape or textbox — `.../AlternateContent/Choice/drawing/.../wsp/txbx/txbxContent/p/r` — are never enumerated, even though they extract fine once the full path is known.

Use two passes for a complete manifest:

```bash
# pass 1 — pictures hanging directly off a run
officecli query "$FILE" picture --json | jq -r '.data.results[].path'

# pass 2 — pictures nested inside shape / textbox containers
officecli query "$FILE" AlternateContent --json | jq -r '.data.results[].path' | tr -d '\r' | while read p; do
  officecli get "$FILE" "$p" --depth 12 | grep ' (picture) '
done
```

**`tr -d '\r'` in pass 2 is mandatory on Windows, not cosmetic.** officecli emits CRLF, so `read p` captures a trailing `\r` and every `get` fails with `Malformed path segment 'AlternateContent[1]'. Expected 'name[index]'`. Without the strip, the loop silently produces zero output.

If you only need the **paragraphs** that host images (for example, to attach review comments), you can skip the `--depth` descent entirely — truncate every path at the run and dedupe:

```bash
{ officecli query "$FILE" picture --json          | jq -r '.data.results[].path'
  officecli query "$FILE" AlternateContent --json | jq -r '.data.results[].path'
} | tr -d '\r' | sed 's#/r\[[0-9]*\].*##' | sort -u
```

## Choice vs Fallback

`mc:AlternateContent` renders each shape twice: a DrawingML `Choice` branch and a VML `Fallback` branch carrying the **same** `r:embed`.

- Prefer `Choice`. The `Fallback` path appears in a `--depth` dump but is not navigable — `get --save` on it fails with `No textbox found ... Available children: fill/stroke/imagedata/lock/textbox`.
- **Dedupe by `relId`, not by path.** Both branches point at one binary; extracting both writes the same image twice.

## Commenting on an image

Comment anchors are paragraph-level (`<w:commentRangeStart>` is a sibling of `<w:r>`, never nested inside one). Anchor on the paragraph that hosts the image:

```bash
officecli add "$FILE" '/body/p[@paraId=XXXXXXXX]' --type comment \
  --prop author="Reviewer" --prop text="…"
officecli save "$FILE"
```

Never anchor on a textbox-internal path. `add --type comment` exits 0 and prints `Added comment at /comments/comment[1]`, but the anchor lands inside `txbxContent` — the comment is trapped in the floating shape instead of sitting on the body line, and `validate` reports no new errors. The `sed` truncation above prevents this.

A plain run path `/body/p[N]/r[M]` is safe: officecli hoists it to the parent paragraph automatically.

Also dedupe by paragraph, not by image — one floating shape can carry several images, and looping per image stacks identical balloons on one line.

## Example

```bash
officecli get report.docx '/body/p[3]/r[1]'
```

```
/body/p[3]/r[1] (picture)
  relId: rId10
  alt: Site plan
  width: 15.5cm
  height: 21.9cm
```

---
*Based on OfficeCLI v1.0.148*
