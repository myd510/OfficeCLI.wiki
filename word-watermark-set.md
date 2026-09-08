# Word: Watermark - set

Modify watermark text, color, font, opacity, and rotation.

**Path:** `/watermark`

## Properties

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `text` | text | Watermark text |
| `color` | hex color | Color |
| `font` | font name | Font |
| `opacity` | decimal | Opacity |
| `rotation` | degrees | Rotation |

## Examples

```bash
officecli set report.docx /watermark --prop text=APPROVED --prop color=00FF00
```

---
*Based on OfficeCLI v1.0.64*
