# Word: Revision (tracked changes)

The `revision` API exposes Word's tracked-changes surface — individual edits to runs, paragraphs, table cells/rows/cols, and section properties — under a single canonical key.

> **v1.0.98 rename:** the legacy `trackChange.*` keys are gone (no alias). Use `revision.*`. PackageProperties' per-save counter was simultaneously renamed `revision` → `revisionNumber` so the `revision` namespace is free for tracked changes.

## Two namespaces

| Key | Purpose | Verbs |
|-----|---------|-------|
| `revision.type` | **Create** a tracked change | `ins` / `del` / `format` / `moveFrom` / `moveTo` |
| `revision.action` | **Act** on an existing tracked change | `accept` / `reject` |

Bare `revision=...` is rejected up-front. Mixing `revision.action` with any creation key is rejected as ambiguous intent.

### Attribution sub-keys (used with `revision.type`)

| Key | Notes |
|-----|-------|
| `revision.author` | Author name (also acts as a trigger for paragraph mark / row inserts when paired with `add` — see below) |
| `revision.date` | ISO timestamp; defaults to now (UTC) |
| `revision.id` | Numeric revision id; allocated from the shared `paraId` pool when omitted |

## Creating revisions

```bash
# Wrap a run as an insertion
officecli set report.docx /body/p[1]/r[1] --prop revision.type=ins --prop revision.author=Alice --prop revision.date=2026-05-20T10:00:00Z

# Mark a paragraph's content + ¶ as inserted (add path)
officecli add report.docx /body --type paragraph --prop text="New section" --prop revision.author=Alice

# Mark a row as inserted (row scope only — no cell-content cascade)
officecli add report.docx /body/tbl[1] --type row --prop revision.author=Alice

# Capture an rPrChange / pPrChange diff on a set
officecli set report.docx /body/p[1]/r[1] --prop bold=true --prop revision.type=format --prop revision.author=Bob

# Paired move-range markers (run-level path — paragraph-level move-tracking is not supported)
officecli move report.docx "/body/p[3]/r[1]" --to "/body/p[1]" --index 1 --prop revision.author=Alice
# (move + revision auto-pairs moveFrom/moveTo internally, matching w:id on both wrappers)

# Delete with a tracked deletion wrapper
officecli remove report.docx /body/p[5] --prop revision.author=Alice
```

**Move tracking is run-level only.** `move` + `revision.author` on a paragraph-level path (`/body/p[N]`) is rejected with "move + trackChange is supported for run-level paths only" — target the run inside the paragraph instead (`/body/p[N]/r[M]`).

`set` + `revision.type` also extends to `sectPrChange` / `tblPrChange` / `trPrChange` / `tcPrChange`, and table-level set + revision captures `tblGridChange` when the parent grid mutates. Per-row `tblPrExChange` cascades so Mac Word renders table-level revisions.

## Tracked Find & Replace

`set --find … --replace … --prop revision.author=…` performs a Word-UI-style tracked Find&Replace: matched text is wrapped as `<w:del>` (original) + `<w:ins>` (replacement) with the supplied author/date attribution.

```bash
officecli set report.docx / --find draft --replace final \
  --prop revision.author=Alice --prop revision.date=2026-05-25T10:00:00Z
```

## Acting on revisions

Whole-document accept/reject:

```bash
officecli set report.docx /revision --prop revision.action=accept
officecli set report.docx /revision --prop revision.action=reject
```

Per-target via selector:

```bash
# By author
officecli set report.docx '/revision[@author=Alice]' --prop revision.action=accept

# By type
officecli set report.docx '/revision[@type=ins]' --prop revision.action=reject

# Combined filter
officecli set report.docx '/revision[@author=Bob][@type=del]' --prop revision.action=accept

# By index
officecli set report.docx /revision[3] --prop revision.action=accept
```

`/revision` is the canonical path. When a revision carries `w:id`, the path keys off it (stable across edits); otherwise `[N]` is the fallback. Get loud-fails on missing `@id` rather than silently misrouting.

## Query

```bash
# Enumerate all revisions
officecli query report.docx revision

# Filter — bare short names (v1.0.133+); the dotted revision.author/revision.type form also still works
officecli query report.docx 'revision[@author=Alice]'
officecli query report.docx 'revision[@type=format]'
```

> **Note:** query selectors are **unprefixed** — `revision[@type=...]`, not `/revision[@type=...]` (the leading-slash form is valid on `set`'s per-target selector, which has no post-filter, but is rejected on `query`). Prior to v1.0.133, `query`'s bare `@author`/`@type` were silently dropped by a post-filter step (matched at the handler, then discarded before reaching results) — only the dotted `revision.author`/`revision.type` form worked. Both bare and dotted forms now work identically on `query`.

Query covers the full revision type set: `ins`, `del`, `format`, `moveFrom`, `moveTo`, `paraMarkIns`, `rPrChange`, `pPrChange`, `sectPrChange`, `tblPrChange`, `trPrChange`, `tcPrChange`, `tblGridChange`. The `nativePath` sub-key carries the underlying OOXML path for tooling.

## Get-only attributes

These read-only keys surface on `get` / `query revision` nodes for the property-change and paragraph-mark revision shapes. They are created implicitly via `revision.author` / `revision.date` / `revision.id` on the host element (or on `dump`→`batch` replay), not set directly.

| Key | Type | Description |
|-----|------|-------------|
| `paraMarkIns.author` | string | Author of a paragraph-mark-only insertion (the ¶ mark itself tracked as inserted, distinct from a run-level `w:ins`). On dump→batch the emitter rewrites it to bare `revision.author` on the synthetic paragraph. |
| `paraMarkIns.date` | string | ISO-8601 timestamp companion to `paraMarkIns.author`. |
| `paraMarkIns.id` | int | `w:id` of the paragraph-mark insertion. Get-only companion to `paraMarkIns.author`/`.date`. |
| `paraMarkDel.author` | string | Author of a paragraph-mark deletion (the ¶ join tracked as a deletion). Deletion counterpart of `paraMarkIns.author`. |
| `paraMarkDel.date` | string | ISO-8601 timestamp companion to `paraMarkDel.author`. |
| `paraMarkDel.id` | int | `w:id` of the paragraph-mark deletion. Get-only. |
| `sectPrChange.author` | string | Author of a `w:sectPrChange` on a section (`revision.type=format` equivalent at section scope; snapshot lives in a different OOXML wrapper than rPrChange/pPrChange). |
| `sectPrChange.date` | string | ISO-8601 timestamp companion to `sectPrChange.author`. |
| `sectPrChange.id` | string | Stable `w:id` companion to `sectPrChange.author`; preserved across dump→batch so the marker's identity survives the round-trip. |
| `tblPrChange.author` | string | Author of a `w:tblPrChange` on a table (table-properties revision — borders/style/layout snapshot). |
| `tblPrChange.date` | string | ISO-8601 timestamp companion to `tblPrChange.author`. |
| `trPrChange.author` | string | Author of a `w:trPrChange` on a table row (row-properties revision — row height/header/cantSplit snapshot). Separate from `w:trPr/w:ins` (= row insertion). |
| `trPrChange.date` | string | ISO-8601 timestamp companion to `trPrChange.author`. |
| `tcPrChange.author` | string | Author of a `w:tcPrChange` on a table cell (cell-properties revision — borders/shading/width snapshot). Separate from `w:tcPr/w:cellIns/w:cellDel`. |
| `tcPrChange.date` | string | ISO-8601 timestamp companion to `tcPrChange.author`. |
| `revision.beforeLost` | bool | Get-only signal: true when a `*PrChange` 'before' snapshot cannot round-trip through dump→batch (the prior-formatting baseline is lost on replay), letting the batch emitter warn rather than silently drop it. |

## Round-trip

`dump` → `batch` round-trips real `tblPrChange` / `trPrChange` / `tcPrChange` diffs (not lossy synthesizations). Contiguous `moveFrom` / `moveTo` wraps are coalesced into single ranges. Per-row `tblPrExChange` uses unique revision ids on cascade so Mac Word doesn't fold them together.

## Disambiguation

| Word | Meaning |
|------|---------|
| `revision` | Data — a tracked edit (this page) |
| `revisionNumber` | Per-save counter on `docProps/core.xml`, surfaced in Word's *File → Info → Properties → Revision number* |
| `trackChanges` | (v1.0.132+) Alias for `trackRevisions` — the document-level Track Changes **mode** toggle (Word: Review → Track Changes), distinct from the per-run/paragraph `revision.type` keys that author tracked-change data on this page. `set report.docx /settings --prop trackRevisions=true` (or `--prop trackChanges=true`) turns the document into tracked mode; `get report.docx /` surfaces `trackRevisions=true` directly in `format` (canonical key only — `trackChanges` never appears on readback). Set-only on `/settings` or `/`; no `add`. |

## See Also

- [Word run set](word-run-set) — `revision.type` / `revision.action` on a run
- [Word paragraph set](word-paragraph-set) — paragraph + cell + row + col scopes
- [Word reference](word-reference)

---
*Based on OfficeCLI v1.0.133*
