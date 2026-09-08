# PowerPoint: Slide Comment

Legacy slide-anchored comments. Full add / get / query / set / remove lifecycle.

**Path:** `/slide[N]/comment[M]` (1-based, document order on the slide)

Comments live in two parts:
- Presentation-level **CommentAuthorsPart** (`commentAuthors.xml`) — deduplicated authors with monotonic ids
- Per-slide **SlideCommentsPart** (`comments/commentN.xml`)

Authors are deduplicated by `name`+`initials`; the SlideCommentsPart is dropped automatically when the last comment on a slide is removed.

## add

```bash
officecli add slides.pptx /slide[1] --type comment \
  --prop text="Review this metric" \
  --prop author="Alice" --prop initials="AS" \
  --prop x=2cm --prop y=3cm
```

| Property | Default | Description |
|----------|---------|-------------|
| `text` | *(required)* | Comment body |
| `author` | — | Author name (creates a new CommentAuthor entry on first use) |
| `initials` | — | Author initials (used together with name for dedup) |
| `date` | now (UTC) | ISO timestamp |
| `x` / `y` | `0` | Anchor position on the slide (EMU or unit-qualified: `cm`, `in`, `pt`) |
| `direction` / `dir` | — | `rtl` prepends a U+200F bidi mark to the comment body so RTL scripts render right-to-left in Word/PowerPoint reviewers; round-trips through Add and Set. |

## get

```bash
officecli get slides.pptx '/slide[1]/comment[1]'
```

Returns `text`, `author`, `initials`, `date`, `x`, `y`, `index`.

## query

```bash
officecli query slides.pptx 'comment'              # all comments across slides
officecli query slides.pptx '/slide[2]/comment'    # filter to one slide
```

## set

In-place edit of any of the same properties. Author/initials edits flow back into the workbook-level `CommentAuthor` entry.

```bash
officecli set slides.pptx /slide[1]/comment[1] --prop text="Approved"
officecli set slides.pptx /slide[1]/comment[1] --prop x=5cm --prop y=2cm
```

## remove

```bash
officecli remove slides.pptx /slide[1]/comment[1]
```

The hosting `SlideCommentsPart` is removed automatically when the last comment on the slide is deleted.

## Notes

- Both **legacy slide-anchored comments** and **PowerPoint 365 modern threaded comments** (`p188:cmLst`) are now read on Get and round-tripped through dump. The Add/Set surface above creates legacy comments; modern threaded comments authored in PowerPoint 365 are preserved on save with their replies intact.
- For collaborative review markers that travel with the watch preview, see [`mark`](command-mark) instead.

## See Also

- [Slide](ppt-slide) — Slide-level operations
- [Notes](ppt-notes) — Speaker notes (different model)
- [PowerPoint Reference](powerpoint-reference) — All PPT elements

---
*Based on OfficeCLI v1.0.97*
