# PowerPoint: Speaker Notes

Speaker notes attached to slides.

**Path:** `/slide[N]/notes`

## Operations

- [add](ppt-notes-add) - Add speaker notes to a slide

## get

```bash
officecli get slides.pptx /slide[1]/notes
```

## set

```bash
officecli set slides.pptx /slide[1] --prop notes="Updated speaker notes"
```

---
*Based on OfficeCLI v1.0.64*
