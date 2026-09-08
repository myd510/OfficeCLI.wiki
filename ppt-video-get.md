# PowerPoint: Video / Audio - get

Get video or audio element properties.

**Path:** `/slide[N]/video[M]`

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `name` | string | Media element name |
| `id` | number | Shape ID |
| `autoplay` | boolean | Auto-play on slide show |
| `volume` | number | Volume level (0-100) |
| `x`, `y` | string | Position |
| `width`, `height` | string | Size |
| `rotation` | string | Rotation angle (degrees) |
| `opacity` | string | Opacity (0.0-1.0) |
| `trimStart` | string | Trim start (ms) |
| `trimEnd` | string | Trim end (ms) |

## Examples

```bash
officecli get slides.pptx /slide[1]/video[1]
officecli get slides.pptx /slide[1]/video[1] --json
```

## See Also

- [Video add](ppt-video-add) - Insert video/audio
- [Video set](ppt-video-set) - Modify video properties

---
*Based on OfficeCLI v1.0.64*
