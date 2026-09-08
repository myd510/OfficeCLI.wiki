# PowerPoint: Zoom - Add

Add a slide zoom element to a slide.

**Type:** `zoom`, `slidezoom`, `slide-zoom`

**Parent:** `/slide[N]`

## Properties

| Property | Required | Default | Description |
|----------|:--------:|---------|-------------|
| `target` / `slide` | Yes | - | Target slide number |
| `x` | No | centered | Horizontal position (EMU or cm/in/pt/px) |
| `y` | No | centered | Vertical position |
| `width` | No | ~8cm | Width |
| `height` | No | ~4.5cm | Height |
| `name` | No | auto | Element name |
| `returntoparent` | No | false | Return to parent slide after zoom |
| `transitiondur` | No | 1000 | Transition duration in ms |

> **Note:** Falls back to hyperlink-to-slide for older PowerPoint versions.

## Examples

```bash
officecli add pres.pptx /slide[1] --type zoom --prop target=3 --prop x=2cm --prop y=3cm
officecli add pres.pptx /slide[1] --type slidezoom --prop target=5 --prop returntoparent=true
```

## See Also

- [PPT-Zoom](ppt-zoom) - Zoom element reference
- [PowerPoint Reference](powerpoint-reference) - All PowerPoint elements

---
*Based on OfficeCLI v1.0.64*
