# PowerPoint (.pptx) Reference

Complete reference for OfficeCLI operations on PowerPoint documents.

## Elements

| Element | Path | Operations |
|---------|------|------------|
| [Presentation](ppt-presentation) | `/` | [set](ppt-presentation-set), [get](ppt-presentation-get) |
| [Slide](ppt-slide) | `/slide[N]` | [add](ppt-slide-add), [set](ppt-slide-set) |
| [Shape](ppt-shape) | `/slide[N]/shape[M]` | [add](ppt-shape-add), [set](ppt-shape-set) |
| [Placeholder](ppt-placeholder) | `/slide[N]/placeholder[X]` | set (same as Shape) |
| [Picture](ppt-picture) | `/slide[N]/picture[M]` | [add](ppt-picture-add), [set](ppt-picture-set) |
| [Table](ppt-table) | `/slide[N]/table[M]` | [add](ppt-table-add), [set](ppt-table-set) |
| [Chart](ppt-chart) | `/slide[N]/chart[M]` | [add](ppt-chart-add), [set](ppt-chart-set) |
| [Theme](ppt-theme) | `/theme` | get, set |
| [Morph Check](ppt-morph-check) | `/morph-check` | get |
| [Connector](ppt-connector) | via shape index | [add](ppt-connector-add), [set](ppt-connector-set), get |
| [Group](ppt-group) | `/slide[N]/group` | [add](ppt-group-add), set, get |
| [Video / Audio](ppt-video) | `/slide[N]/video[M]` | [add](ppt-video-add), [set](ppt-video-set), [get](ppt-video-get) |
| [Equation](ppt-equation) | `/slide[N]/equation` | [add](ppt-equation-add), set |
| [Diagram (mermaid)](diagram) | `/slide[N]` (add only — synthesized into shapes or a picture; no persistent `diagram` node) | [add](diagram) |
| Slide Master | `/slidemaster[N]` | get, set (name, shapes) |
| Slide Layout | `/slidelayout[N]` | get, set (name, shapes) |
| [Paragraph](ppt-paragraph) | `/slide[N]/shape[M]/paragraph[P]` | [add](ppt-paragraph-add), set, get |
| [Run](ppt-run) | `/slide[N]/shape[M]/paragraph[P]/run[R]` | [add](ppt-run-add), set, get |
| [Notes](ppt-notes) | `/slide[N]/notes` | [add](ppt-notes-add) |
| [Comment](ppt-comment) | `/slide[N]/comment[M]` | [add, get, query, set, remove](ppt-comment) |
| [Zoom](ppt-zoom) | `/slide[N]/zoom[M]` | [add](ppt-zoom-add), set, get, query, remove |
| [3D Model](ppt-3dmodel) | `/slide[N]/model3d[M]` | [add](ppt-3dmodel-add), set, get, remove |
| [OLE Object](ppt-ole) | `/slide[N]/ole[M]` | [add](command-add-ppt#ole--embedded-object), [set](ppt-ole#set), [get](ppt-ole#get-attributes), [query](ppt-ole#query), [remove](ppt-ole#remove) |
| [Modern Comment](ppt-moderncomment) | `/slide[N]/modernComment[K]` | [add](ppt-moderncomment), set, get, query, remove |
| [Animation](ppt-animation) | `/slide[N]/shape[M]/animation[K]`, `/slide[N]/chart[M]/animation[K]` | [add](ppt-animation), set, get, query, remove |

> **Slide Master / Slide Layout get readback:** in addition to `name` and `shapes`, `get /slidemaster[N]` returns `layoutCount` (number of layouts under the master) and `shapeCount` (background Shape + Picture count on the master's shape tree).

## Path Shortcuts

| Shorthand | Expands to | Description |
|-----------|-----------|-------------|
| `/slide[1]/table[1]/cell[2,3]` | `/slide[1]/table[1]/tr[2]/tc[3]` | Table cell by row,col |

## Stable ID Addressing

Elements can be referenced by stable ID or name instead of positional index:

| Path | Description |
|------|-------------|
| `shape[@id=5]` | Shape by cNvPr ID |
| `shape[@name=MyShape]` | Shape by name (case-insensitive) |
| `picture[@id=8]` | Picture by ID |
| `table[@id=12]` | Table by ID |
| `chart[@id=10]` | Chart by ID |
| `connector[@id=15]` | Connector by ID |
| `group[@id=20]` | Group by ID |

Get output now returns `@id=` paths when available, making them stable across insertions/deletions.

**Deterministic IDs:** Shape IDs are assigned using a global increment counter (starting from max existing ID), ensuring reproducible results across identical batch scripts. Word paraId/textId use the same deterministic approach.

**Morph name matching:** `shape[@name=MyBox]` matches both `MyBox` and `!!MyBox` (morph prefix). This means you don't need to know whether the `!!` prefix has been applied.

## View Modes

```bash
# Get element tree
officecli get slides.pptx /slide[1] --depth 2

# Get raw properties
officecli get slides.pptx /slide[1]/shape[1]
```

## Raw XML Parts

| Part Path | Description |
|-----------|-------------|
| `/` or `/presentation` | Presentation XML |
| `/slide[N]` | Slide XML |
| `/slideMaster[N]` | Master XML |
| `/slideLayout[N]` | Layout XML |
| `/noteSlide[N]` | Notes XML |

XPath prefixes: `p` (PresentationML), `a` (DrawingML), `r` (Relationships)

```bash
officecli raw slides.pptx /slide[1]
officecli raw slides.pptx /slideMaster[1]
```

---
*Based on OfficeCLI v1.0.64*
