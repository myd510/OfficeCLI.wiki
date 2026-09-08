# PowerPoint: Video - Set

Modify video and audio playback properties.

**Path:** `/slide[N]/video[M]` or `/slide[N]/audio[M]`

## Properties

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `x`, `y` | EMU or units | Position |
| `width`, `height` | EMU or units | Size |
| `volume` | 0-100 | Playback volume |
| `autoplay` | bool | Auto-play on slide show |
| `trimStart` | milliseconds | Trim start point |
| `trimEnd` | milliseconds | Trim end point |

## Examples

```bash
# Update video playback
officecli set slides.pptx /slide[1]/video[1] --prop volume=60 --prop autoplay=true --prop trimStart=1000

# Update audio trimming
officecli set slides.pptx /slide[1]/audio[1] --prop trimStart=2000 --prop trimEnd=25000

# Disable autoplay
officecli set slides.pptx /slide[1]/video[1] --prop autoplay=false
```

---
*Based on OfficeCLI v1.0.64*
