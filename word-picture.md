# Word: Picture / Image

Inline or floating image embedded in the document.

**Path:** (inline within paragraphs or floating in body)

## Operations

- [add](word-picture-add) - Add inline or floating images
- [get](word-picture-get) - Read attributes and extract the image binary
- set - Modify picture properties (see below)

## set

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `width`, `height` | EMU or units | Size |
| `alt` | text | Alternative text |
| `wrap` | `inline`, `square`, `tight`, `through`, `topAndBottom`, `behindText`, `inFrontOfText` | Text wrapping mode |
| `hposition` | EMU or units | Horizontal position |
| `vposition` | EMU or units | Vertical position |
| `hrelative` | `margin`, `page`, `column`, `character`, `leftMargin`, `rightMargin`, `insideMargin`, `outsideMargin` | Horizontal position reference |
| `vrelative` | `margin`, `page`, `paragraph`, `line`, `topMargin`, `bottomMargin`, `insideMargin`, `outsideMargin` | Vertical position reference |
| `behindText` | bool | Place image behind text (floating only) |
| `rotation` | degrees | Rotation angle (decimal supported) |
| `crop` | percentage (0-100) | Crop all sides |
| `cropLeft` / `cropRight` / `cropTop` / `cropBottom` | percentage | Per-side crop |
| `brightness` | -100..100 | Brightness adjustment |
| `contrast` | -100..100 | Contrast adjustment |

## get Attributes

| Attribute | Description |
|-----------|-------------|
| `layout` | `inline` or `anchor` |
| `wrap` | Text wrap type (for anchor) |
| `x`, `y` | Position (cm) |
| `width`, `height` | Size (cm) |
| `hrelative`, `vrelative` | Position reference frames |
| `behindText` | Whether image is behind text |

## query

```bash
officecli query report.docx "image"
officecli query report.docx "image:no-alt"
```

## Examples

```bash
# Set tight text wrap
officecli set report.docx '/body/p[3]/picture[1]' --prop wrap=tight

# Position floating image relative to page
officecli set report.docx '/body/p[3]/picture[1]' --prop hposition=2cm --prop hrelative=page --prop vposition=5cm --prop vrelative=page

# Place image behind text as background
officecli set report.docx '/body/p[1]/picture[1]' --prop behindText=true
```

---
*Based on OfficeCLI v1.0.64*
