# Word (.docx) Reference

Complete reference for OfficeCLI operations on Word documents.

## Elements

| Element | Path | Operations |
|---------|------|------------|
| [Document](word-document) | `/` | [set](word-document-set) |
| [Paragraph](word-paragraph) | `/body/p[N]` | [add](word-paragraph-add), [set](word-paragraph-set) |
| [Run](word-run) | `/body/p[N]/r[M]` | [add](word-run-add), [set](word-run-set) |
| [Table](word-table) | `/body/tbl[N]` | [add](word-table-add), [set](word-table-set) |
| [Header/Footer](word-header-footer) | `/header[N]`, `/footer[N]` | [add](word-header-footer-add), [set](word-header-footer-set) |
| [Watermark](word-watermark) | `/watermark` | [add](word-watermark-add), [set](word-watermark-set) |
| [Section](word-section) | `/section[N]` | [add](word-section-add), [set](word-section-set) |
| [Picture](word-picture) | (inline/floating) | [add](word-picture-add), set, get |
| [Shape](word-shape) | `/body/shape[N]` | add, set, get (raw preview only), remove |
| [Textbox](word-textbox) | `/body/textbox[N]` | add, set, get (raw preview only), remove |
| [OLE Object](word-ole) | `/body/ole[N]`, `/header[N]/ole[M]`, `/footer[N]/ole[M]` | [add](command-add-word#ole--embedded-object), [set](word-ole#set), [get](word-ole#get-attributes), [query](word-ole#query), remove |
| [Bookmark](word-bookmark) | `/bookmark[Name]` | [add](word-bookmark-add), [set](word-bookmark-set) |
| [Footnote/Endnote](word-footnote) | `/footnote[N]`, `/endnote[N]` | [add](word-footnote-add), remove |
| [Hyperlink](word-hyperlink) | (inline) | [add](word-hyperlink-add) |
| [Comment](word-comment) | (attached) | [add](word-comment-add) |
| [TOC](word-toc) | `/toc[N]` | [add](word-toc-add), remove |
| [Equation](word-equation) | (inline/block) | [add](word-equation-add) |
| [Diagram (mermaid)](diagram) | `/body` (add only — synthesized into a native group of shapes or a picture; no persistent `diagram` node) | [add](diagram) |
| [Style](word-style) | `/styles/{StyleId}` | [add](word-style-add), [set](word-style-set) |
| [Numbering](word-numbering) | `/numbering/abstractNum[@id=N]`, `/numbering/num[@id=N]`, `/.../level[L]` | [add](word-numbering) (`abstractNum`/`num`/`lvl`/`tab`), set, get, query, remove |
| [Chart](word-chart) | `/chart[N]` | [add](word-chart-add), [set](word-chart-set), remove |
| [Field](word-field) | (inline) | [add](word-field-add) |
| [Break](word-break-add) | (inline) | [add](word-break-add) |
| [SDT/Content Control](word-sdt) | `/body/sdt[N]` | [add](word-sdt-add), set, remove |
| [Form Field](word-formfield) | `/formfield[N]` or `/formfield[Name]` | [add](word-formfield), [set](word-formfield), get |
| [Chart Axis](word-chart-axis) | `/chart[N]` (axis context) | [set](word-chart-axis), get |
| [Chart Series](word-chart-series) | `/chart[N]/series[K]` | [add](word-chart-series), set, get, remove |
| [Field Char](word-fieldchar) | `/body/p[@paraId=X]/r[N]` | [set](word-fieldchar), get, query, remove |
| [Instruction Text](word-instrtext) | `/body/p[@paraId=X]/r[N]` | [set](word-instrtext), get, query, remove |
| [Permission Start](word-permstart) | `/body/p[N]/permStart[M]` | [add](word-permstart), get, remove |
| [Positional Tab](word-ptab) | `/body/p[@paraId=X]/r[N]` | [add](word-ptab), set, get, query, remove |

## Path Aliases

Human-friendly path names are accepted as aliases:

| Alias | Short Form | Example |
|-------|-----------|---------|
| `paragraph` | `p` | `/body/paragraph[1]` = `/body/p[1]` |
| `run` | `r` | `/body/p[1]/run[1]` = `/body/p[1]/r[1]` |
| `table` | `tbl` | `/body/table[1]` = `/body/tbl[1]` |
| `row` | `tr` | `/body/tbl[1]/row[1]` = `/body/tbl[1]/tr[1]` |
| `cell` | `tc` | `/body/tbl[1]/tr[1]/cell[1]` = `/body/tbl[1]/tr[1]/tc[1]` |

## Stable Element Addressing

Paragraphs have auto-assigned `w14:paraId` and `w14:textId` for stable addressing across edits:

| Path | Description |
|------|-------------|
| `/body/p[@paraId=XXXXXXXX]` | Navigate to paragraph by paraId |
| `/body/p[@textId=XXXXXXXX]` | Navigate to paragraph by textId |
| `/picture[@id=N]` | Navigate to picture by docPr ID |
| `/chart[@id=N]` | Navigate to chart by docPr ID |
| `/comments/c[@commentId=N]` | Navigate to comment by commentId |
| `/body/sdt[@sdtId=N]` | Navigate to SDT/content control by sdtId |

- `paraId` is assigned on creation and preserved across edits
- `textId` refreshes when paragraph content changes (set, find-replace, add/remove run)
- `docPr` IDs are auto-deduped on open
- Get output now returns stable ID paths (e.g., `p[@paraId=...]` instead of `p[N]`)

## Tracked changes (revisions)

See [Word: Revision](word-revision) for the full surface. Quick recap:

- `revision.type` creates a revision (`ins` / `del` / `format` / `moveFrom` / `moveTo`)
- `revision.action` acts on one (`accept` / `reject`) — typically via the `/revision` selector
- Per-target accept/reject: `set <doc> '/revision[@author=Alice][@type=ins]' --prop revision.action=accept`
- `revisionNumber` (renamed from `revision` in v1.0.98) is the per-save counter on `docProps/core.xml`, *not* a tracked edit.

## Root containers

`get /` enumerates these root-level containers (mirroring the `/numbering` pattern). This is the surface that `dump` walks when emitting a replayable batch script:

- `/body` — main document body
- `/styles` — style table
- `/numbering` — list templates
- `/comments` — comments part (excludes separator/continuation system rows)
- `/footnotes` — footnotes part (excludes separator/continuation system rows)
- `/endnotes` — endnotes part (excludes separator/continuation system rows)

Inline section breaks inside the body are surfaced on the relevant paragraph's Get output so dump can replay them in document order.

## Dotted-attr fallback (Tier-3 Set)

For OOXML attributes not exposed as first-class properties, OfficeCLI accepts dotted paths that mirror the OOXML element hierarchy. The fallback works on **all** Word elements via `add` and `set`: paragraph, run, table, row, cell, section, styles, header/footer.

```bash
# Set a deep paragraph property
officecli set report.docx /body/p[1] --prop pPr.spacing.lineRule=auto

# Set a run property
officecli set report.docx '/body/p[1]/r[1]' --prop rPr.bdr.val=single
```

Values are validated for known enum / long-tail boolean attributes. Unknown attributes write through as raw XML.

## Track Changes

Accept or reject all tracked changes in a document:

```bash
# Accept all changes (apply insertions, remove deletions)
officecli set report.docx / --prop accept-changes=all

# Reject all changes (remove insertions, restore deletions)
officecli set report.docx / --prop reject-changes=all
```

Handles: insertions, deletions, formatting changes, section/table/paragraph property changes, move markers.

## Hyperlink Set

Modify hyperlink target and display text:

```bash
officecli set report.docx /body/p[1]/hyperlink[1] --prop url=https://example.com --prop text="Click here"
```

Properties: `url`/`link`/`href` (target URI), `text` (display text).

## Raw XML Parts

For low-level operations using the `raw` and `raw-set` commands:

| Part Path | Description |
|-----------|-------------|
| `/document` (default) | Main document body XML |
| `/styles` | Style definitions XML |
| `/numbering` | List/numbering definitions |
| `/settings` | Document settings |
| `/header[N]` | Header XML (0-based for raw) |
| `/footer[N]` | Footer XML (0-based for raw) |

XPath namespace prefixes: `w` (WordprocessingML), `r` (Relationships), `a` (DrawingML), `mc` (Markup Compatibility), `wp` (Word Drawing), `wps` (Word Drawing Shape), `v` (VML)

```bash
# View raw document XML
officecli raw report.docx /document

# Remove all bold from document
officecli raw-set report.docx /document --xpath "//w:b" --action remove

# Set justification via raw XML
officecli raw-set report.docx /document --xpath "//w:pPr/w:jc" --action setattr --xml "w:val=center"
```

## Copy Elements

```bash
# Copy a paragraph
officecli add report.docx /body --from /body/p[1]

# Copy a table
officecli add report.docx /body --from /body/tbl[1] --index 0
```

---
*Based on OfficeCLI v1.0.64*
