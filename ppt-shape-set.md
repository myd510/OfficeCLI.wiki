# PowerPoint: Shape - Set

Modify shape properties, text, styling, animation, and sub-elements (runs, paragraphs).

**Path:** `/slide[N]/shape[M]`

## Properties

All properties from [Shape-Add](ppt-shape-add), plus:

> **Dotted font aliases:** `font.<attr>` is accepted as a shortcut on shape and run set/add — e.g. `font.size=14`, `font.color=FF0000`, `font.bold=true`, `font.name=Arial`. These map to the corresponding bare props. Same syntax works on Word run/paragraph.
>
> **Per-script font slots & RTL:** `font.latin` / `font.ea` / `font.cs` set DrawingML's three font slots independently. `direction=rtl|ltr` writes `<a:pPr rtl="1"/>` on every paragraph and `<a:bodyPr rtlCol="1"/>` on the shape. Same props apply to textbox and table cells. See [i18n](i18n).

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `animation` | animation format | Animation effect |
| `textWarp` | warp preset | Text warp / WordArt |
| `image` | file path | Image fill |
| `shadow` | hex color | Shape shadow |
| `glow` | hex color | Shape glow |
| `reflection` | bool | Shape reflection |
| `spacing` / `charSpacing` / `letterSpacing` | points | Character spacing |
| `indent` | EMU or units | Paragraph first-line indent |
| `marginLeft` / `marL` | EMU or units | Paragraph left margin |
| `marginRight` / `marR` | EMU or units | Paragraph right margin |
| `baseline` | `super`/`sub`/`none`/percent | Baseline shift |
| `superscript` | bool | Superscript text |
| `subscript` | bool | Subscript text |
| `textFill` / `textGradient` | gradient format | Gradient fill on text |
| `geometry` / `path` / `preset` | SVG-like path or preset name | Custom geometry path or preset shape (e.g. `roundRect`, `ellipse`) |
| `motionPath` | motion path format | Motion path animation (`none` to remove) |
| `3drotation` / `3d.rotation` | `"rotX,rotY,rotZ"` or `none` | 3D rotation (alias) |
| `3ddepth` / `3d.depth` | points or `none` | Extrusion depth (alias) |
| `flipH` | bool | Flip horizontally |
| `flipV` | bool | Flip vertically |
| `softEdge` | points or `none` | Soft edge radius |
| `blur` | points or `none` | Blur effect radius (e.g. `4`, `4pt`) |
| `pattern` | `<preset>` or `<preset>:fg[:bg]` | Pattern fill: preset (e.g. `pct25`, `ltHorz`, `dkCross`, `weave`, `zigZag`, `diagCross`) plus optional foreground/background colors (default fg=black, bg=white). Mutually exclusive with `fill`/`gradient`. |
| `rot3d` / `rotation3d` | `"rotX,rotY,rotZ"` or `none` | 3D rotation |
| `rotX` | degrees | 3D rotation X-axis |
| `rotY` | degrees | 3D rotation Y-axis |
| `rotZ` | degrees | 3D rotation Z-axis |
| `bevel` / `bevelTop` | preset or `"preset-width-height"` | Top bevel |
| `bevelBottom` | preset or `"preset-width-height"` | Bottom bevel |
| `depth` / `extrusion` | points or `none` | Extrusion depth |
| `material` | `warmMatte`/`plastic`/`metal`/etc. | 3D material |
| `lighting` / `lightRig` | `threePt`/`balanced`/`soft`/`harsh`/etc. | 3D lighting |
| `zorder` / `z-order` | `front`/`back`/`forward`/`backward`/position | Z-order |
| `lineSpacing` | pt or % | Line spacing |
| `spaceBefore` | pt | Space before paragraph |
| `spaceAfter` | pt | Space after paragraph |

> **Note:** When a shape has `fill=none`, setting `shadow`, `glow`, `reflection`, or `softedge` applies the effect to text runs instead of shape-level properties.

> **Note:** For `lineWidth`, bare numbers (no unit suffix) are now treated as **points** instead of EMU.

> **Note:** Custom geometry coordinates now use 0-100 relative space (internally scaled x1000 to OOXML 0-100000). Previously raw EMU-scale integers were required.

## Gradient Format

| Format | Example | Description |
|--------|---------|-------------|
| Simple | `C1-C2` | Two-color linear gradient |
| With angle | `C1-C2-angle` | Linear gradient with angle |
| Custom stops | `C1@30-C2@70` | Custom stop positions (percent) |
| Semicolon linear | `LINEAR;C1;C2;angle` | Explicit linear gradient |
| Semicolon radial | `RADIAL;C1;C2` | Radial gradient |
| Semicolon path | `PATH;C1;C2` | Path gradient |

> **Note:** Gradient readback returns semicolon format (e.g. `linear;C1;C2;angle`).

## Character-offset formatting (`range=`, v1.0.131+)

Format a character span within a shape/textbox without addressing an individual run — set it on the **shape or paragraph path**, not on `run[K]`:

```bash
officecli set slides.pptx /slide[1]/shape[1] --prop range=11:18 --prop bold=true --prop color=FF0000
officecli set slides.pptx /slide[1]/shape[1]/paragraph[1] --prop range=0:5 --prop italic=true
```

- Value is one or more `start:end` spans, **0-based and half-open**, colon-separated; multiple disjoint spans are comma-separated (`range=6:11,20:25`) and normalized to ascending order.
- The paragraph scope is carried by the **path**: a shape path spans all its paragraphs (offsets relative to the concatenated run text across paragraphs), a `/paragraph[P]` path is that paragraph only. A single span may straddle a paragraph boundary.
- The offset-based sibling of `find=` — use `range` when you already know the exact character offsets (e.g. from a live editor selection); use `find` when you only know the text. **`find` and `range` are mutually exclusive** on one call.
- **Formatting only** — `range` requires a format property; `text=` is rejected alongside it.

## Motion Path Format

Format: `"M x y L x y E[-DURATION[-TRIGGER[-delay=N][-easing=N]]]"` or `none`

Coordinates are normalized 0.0-1.0. Use `none` to remove.

```bash
officecli set slides.pptx /slide[1]/shape[1] --prop "motionPath=M 0.0 0.0 L 1.0 1.0 E-500-click"
```

## Animation Format

Format: `EFFECT[-CLASS[-DURATION[-TRIGGER]]]` or `none`

Effects: `appear`, `fade`, `fly`, `zoom`, `wipe`, `bounce`, `float`, `split`, `wheel`, `spin`, `grow`, `swivel`, `checkerboard`, `blinds`, `bars`, `box`, `circle`, `diamond`, `dissolve`, `flash`, `plus`, `random`, `strips`, `wedge`, `bold`, `wave`, `crawl`, `swipe`

Classes: `entrance` (default), `exit`, `emphasis`

Duration: milliseconds (default `400`)

Trigger: `click` (default for 1st animation), `after` (default for subsequent), `with`/`withPrevious`

Additional segments (flexible order after effect name, identified by content):
- **Direction:** `left`, `right`, `up`, `down`
- **delay=N:** Delay in ms
- **easein=N:** Ease-in percentage
- **easeout=N:** Ease-out percentage

> **Note:** Opacity values > 1.0 are treated as percentages.

## Examples

```bash
# Change text and style
officecli set slides.pptx /slide[1]/shape[1] --prop text="Updated text" --prop bold=true

# Move and resize
officecli set slides.pptx /slide[1]/shape[1] --prop x=5cm --prop y=5cm --prop width=15cm --prop height=8cm

# Set animation
officecli set slides.pptx /slide[1]/shape[1] --prop animation=fade-entrance-400
officecli set slides.pptx /slide[1]/shape[1] --prop animation=flyIn-left-300-after-delay=200-easein=50
officecli set slides.pptx /slide[1]/shape[1] --prop animation=zoom-exit-500-with
officecli set slides.pptx /slide[1]/shape[1] --prop animation=none

# Set hyperlink
officecli set slides.pptx /slide[1]/shape[1] --prop link=https://example.com

# Hyperlink with tooltip
officecli set slides.pptx /slide[1]/shape[1] --prop link=https://example.com --prop tooltip="Open docs"

# Internal slide-jump link
officecli set slides.pptx /slide[1]/shape[1] --prop link="slide[3]"
officecli set slides.pptx /slide[1]/shape[1] --prop link=nextslide
officecli set slides.pptx /slide[1]/shape[1] --prop link=firstslide  # firstslide / lastslide / nextslide / previousslide
```

## Run Properties

Set properties on a specific text run within a shape.

**Path:** `/slide[N]/shape[M]/run[K]`

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `text` | text | Run text |
| `font` | font name | Font |
| `size` | number (pt) | Size |
| `bold` | bool | Bold |
| `italic` | bool | Italic |
| `color` | hex RGB | Color |
| `underline` | `single`, `double`, `heavy`, `dotted`, `dash`, `wavy`, `none` | Underline |
| `strike` | `single`, `double`, `none` | Strikethrough |
| `spacing` / `charSpacing` | points | Character spacing |
| `baseline` | `super`, `sub`, `none`, or percentage | Baseline shift |
| `link` | URL | Hyperlink |

```bash
officecli set slides.pptx /slide[1]/shape[1]/run[1] --prop bold=true --prop color=FF0000
```

## Paragraph Properties

Set properties on a specific paragraph.

**Path:** `/slide[N]/shape[M]/paragraph[P]`

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `align` | `left`, `center`, `right`, `justify` | Alignment |
| `link` | URL | Hyperlink (applies to all runs) |
| `lineSpacing` | pt or % | Line spacing |
| `spaceBefore` | pt | Space before paragraph |
| `spaceAfter` | pt | Space after paragraph |
| + all run properties | | Applied to all runs |

```bash
officecli set slides.pptx /slide[1]/shape[1]/paragraph[1] --prop align=center
```

## Output

When setting position-related properties (`x`, `y`, `width`, `height`), the output includes coordinate info and overlap warnings:

```
Updated /slide[1]/shape[1]: x=5cm, y=5cm
  x: 5cm  y: 5cm  width: 10cm  height: 5cm
  WARNING: Same position as Title 1
```

## v1.0.112 additions

- **Text `highlight`** — runs accept `highlight=COLOR` (hex or name) on Add, Set, and Get, and the color renders in `view html`. Writes `<a:highlight>` on `a:rPr` with valid `ST_HexColorRGB`.

## v1.0.105 additions

- Animation effect aliases: `fadeIn` / `fadeOut` accepted as aliases for `fade` with the appropriate preset class.
- All selector verbs (`query`/`set`/`remove`) now share the boolean and/or filter engine on shape paths.

## v1.0.97 additions (animations, effects, text)

- **`underline.color`** on run text properties (also available on docx run) — sets a color for the underline distinct from the text color.
- **Animation surface** (L2/L3):
  - `repeat`, `restart`, `autoReverse` props on `/slide[N]/shape[M]/animation[K]`
  - 15 new template-backed emphasis effects (Pulse, Color Pulse, Teeter, Spin, Grow/Shrink, …)
  - 16 new template-backed exit effects (Boomerang, Pinwheel, Curve Down, …) byte-for-byte aligned with PowerPoint
  - Multi-effect chains + motion-path presets (e.g. `motionPath=arcUp`, `motionPath=curve1`)
  - Chart animations: `/slide[N]/chart[M]/animation[K]` with full Get/Set/Query/Remove parity and `chartBuild=byCategory|bySeries|...` for per-series/category builds
- **Slide transitions**: 12 new PowerPoint 2013+ p15 preset transitions in addition to morph/p14

---
*Based on OfficeCLI v1.0.131*
