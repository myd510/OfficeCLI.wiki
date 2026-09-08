# PowerPoint: Video / Audio

Embedded video and audio media on slides.

**Path:** `/slide[N]/video[M]`, `/slide[N]/audio[M]`

## Operations

- [add](ppt-video-add) - Embed video or audio with playback settings
- [set](ppt-video-set) - Modify volume, autoplay, trimming

## remove

```bash
officecli remove slides.pptx /slide[1]/video[1]
officecli remove slides.pptx /slide[1]/audio[1]
```

---
*Based on OfficeCLI v1.0.64*
