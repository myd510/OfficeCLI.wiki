# PowerPoint: Shape - get

Returned attributes when getting a shape node.

**Path:** `/slide[N]/shape[M]`

## Returned Attributes

| Key | Type | Description |
|-----|------|-------------|
| `name` | string | Shape name |
| `isTitle` | boolean | Whether the shape is a title placeholder |
| `x` | integer | Horizontal position (EMU) |
| `y` | integer | Vertical position (EMU) |
| `width` | integer | Width (EMU) |
| `height` | integer | Height (EMU) |
| `fill` | string | Fill color (hex, e.g. `#4472C4`) or `none` |
| `opacity` | number | Fill opacity (`0`-`1`) |
| `preset` | string | Preset shape type (e.g. `rect`, `roundRect`, `ellipse`, `triangle`) |
| `geometry` | string | Preset shape type (alias for `preset`) |
| `gradient` | string | Gradient definition (e.g., `linear;C1;C2;angle`, `radial;C1;C2`, `path;C1;C2`) |
| `image` | string | Has image fill (`true` if present) |
| `list` | string | Bullet character (e.g., `•`) or auto-number type (e.g., `arabicPeriod`) |
| `font` | string | Font name |
| `size` | number | Font size (pt) |
| `bold` | boolean | Bold text |
| `italic` | boolean | Italic text |
| `underline` | string | Underline style (e.g., `sng`, `dbl`) |
| `strike` | boolean | Strikethrough text |
| `color` | string | Font color (hex, e.g. `#FF0000`) |
| `link` | string | Hyperlink URL |
| `line` | string | Outline color (hex) |
| `lineWidth` | number | Outline width (pt) |
| `lineDash` | string | Outline dash style (`solid`, `dash`, `dot`, `dashDot`) |
| `line.gradient` | string | Gradient outline stop string (canonical readback key for `lineGradient`) |
| `lineCap` | string | Line end cap style (`round`, `flat`, `square`) |
| `lineJoin` | string | Line join style at corners (`round`, `bevel`, `miter`) |
| `miterLimit` | integer | Miter join limit (1000ths of a percent) |
| `cmpd` | string | Compound line style (`sng`, `dbl`, `thickThin`, `thinThick`, `tri`) |
| `lineAlign` | string | Stroke alignment relative to path (`ctr`, `in`) |
| `lineOpacity` | number | Outline opacity (`0`-`1`) |
| `shadow` | string | Shadow (format: `"color-blur-angle-dist-opacity"`) |
| `innerShadow` | string | Inner shadow (format: `"#RRGGBB-blur-angle-dist-opacity"`) |
| `glow` | string | Glow (format: `"color-radius-opacity"`) |
| `reflection` | string | Reflection style: `tight`, `half`, `full` |
| `animation` | string | Animation effect (format: `effectName-class-durationMs`) |
| `rotation` | number | Rotation angle (degrees) |
| `margin` | string | Internal margins (e.g. `91440 91440 91440 91440`) |
| `valign` | string | Vertical alignment (`top`, `center`, `bottom`) |
| `textWarp` | string | Text warp preset (e.g. `wave1`, `archUp`) |
| `autoFit` | string | Auto-fit mode (`normal`, `shape`, `none`) |
| `align` | string | Horizontal text alignment (`left`, `center`, `right`, `justify`; default `left` when textBody exists) |
| `spacing` | number | Character spacing (points) |
| `kern` | integer | Minimum kerning size in 1/100 pt |
| `fontScale` | integer | normAutofit font-scale in OOXML thousandths-of-percent (e.g. `75000`) |
| `lnSpcReduction` | integer | normAutofit line-space reduction in OOXML thousandths-of-percent (e.g. `20000`) |
| `srcRect` | string | Image-fill source crop `l,t,r,b` (perMille) when the blipFill carries a crop |
| `baseline` | string | Baseline shift (`super`, `sub`, `none`, or percentage) |
| `indent` | integer | Paragraph first-line indent (EMU) |
| `marginLeft` | integer | Paragraph left margin (EMU) |
| `marginRight` | integer | Paragraph right margin (EMU) |
| `textFill` | string | Text gradient fill definition |
| `flipH` | boolean | Flipped horizontally |
| `flipV` | boolean | Flipped vertically |
| `zorder` | integer | Z-order position |
| `rot3d` | string | 3D rotation (`"rotX,rotY,rotZ"`) |
| `lighting` | string | Light rig type (e.g., `threePt`, `balanced`) |
| `depth` | number | Extrusion depth (points) |
| `material` | string | 3D material (e.g., `warmMatte`, `plastic`) |
| `bevel` | string | Top bevel preset |
| `bevelBottom` | string | Bottom bevel preset |
| `softEdge` | number | Soft edge radius (points) |
| `lineSpacing` | string | Line spacing: `"1.5x"` (percent) or `"18pt"` (fixed points) |
| `spaceBefore` | string | Space before paragraph (e.g. `"12pt"`) |
| `spaceAfter` | string | Space after paragraph (e.g. `"6pt"`) |
| `effective.size` | length | Inheritance-resolved font size walked up placeholder→layout→master→defaults; suppressed when `size` is set directly on the shape |
| `effective.size.src` | string | Path of the cascade layer that supplied `effective.size` |

> **Note:** The read-only `effective.*` family surfaces inheritance-resolved values for cascaded run/paragraph props — `effective.size`, `effective.font`, `effective.color`, `effective.bold`, `effective.italic`, `effective.underline`, `effective.strike`, `effective.font.latin`, `effective.font.ea`, `effective.font.cs`, `effective.align`, `effective.lineSpacing`, `effective.spaceBefore`, `effective.spaceAfter`, and `effective.direction`. Each value is resolved by walking placeholder→layout→master→presentation defaults, and is suppressed when the corresponding direct key is set on the shape. Every key pairs with an `effective.<key>.src` companion naming the cascade layer (path) that wrote the value.

> **Note:** When shape-level effects (`shadow`, `glow`, `reflection`, `softEdge`) are empty (e.g., for `fill=none` shapes), get reads text-level effects as a fallback.

## Children

A shape node may contain child elements:

- `paragraph` - Text paragraphs
- `run` - Text runs within paragraphs

## Example

```bash
officecli get slides.pptx /slide[1]/shape[1]
```

```
/slide[1]/shape[1] (Shape) (2 children)
  name: Title 1
  isTitle: true
  x: 685800
  y: 2286000
  width: 7772400
  height: 1325563
  fill: #4472C4
  opacity: 1
  preset: roundRect
  font: Calibri
  size: 36
  bold: true
  color: #FFFFFF
  align: center
  valign: middle
  shadow: #000000
```

## Placeholder

Placeholders are special shapes tied to a slide layout slot.

**Path:** `/slide[N]/placeholder[X]`

### Additional Attributes

| Key | Type | Description |
|-----|------|-------------|
| `phType` | string | Placeholder type (`title`, `body`, `ctrTitle`, `subTitle`, `dt`, `ftr`, `sldNum`, `pic`, `chart`, `tbl`, `dgm`) |
| `phIndex` | integer | Placeholder index on the layout |

All shape attributes listed above are also available on placeholder nodes.

### Example

```bash
officecli get slides.pptx /slide[1]/placeholder[0]
```

```
/slide[1]/placeholder[0] (Placeholder) (1 children)
  phType: ctrTitle
  phIndex: 0
  name: Title 1
  x: 685800
  y: 2286000
  width: 7772400
  height: 1325563
  font: Calibri
  size: 44
  bold: true
  color: #000000
  align: center
  valign: middle
```

---
*Based on OfficeCLI v1.0.64*
