# set - PowerPoint (.pptx)

Settable elements in PowerPoint documents.

## Elements

| Element | Path | Reference |
|---------|------|-----------|
| Presentation | `/` | [PPT-Presentation-Set](ppt-presentation-set) |
| Slide | `/slide[N]` | [PPT-Slide-Set](ppt-slide-set) |
| Shape / TextBox | `/slide[N]/shape[M]` | [PPT-Shape-Set](ppt-shape-set) |
| Placeholder | `/slide[N]/placeholder[X]` | [PPT-Placeholder](ppt-placeholder) |
| Picture | `/slide[N]/picture[M]` | [PPT-Picture-Set](ppt-picture-set) |
| Table / Row / Cell | `/slide[N]/table[M]` | [PPT-Table-Set](ppt-table-set) |
| Chart | `/slide[N]/chart[M]` | [PPT-Chart-Set](ppt-chart-set) |
| Video / Audio | `/slide[N]/video[M]` | [PPT-Video-Set](ppt-video-set) |
| Notes | `/slide[N]/notes` | [PPT-Notes](ppt-notes) |

## Find & Format / Find & Replace

```bash
# Format matched text (auto-splits runs)
officecli set slides.pptx '/slide[1]/shape[1]' --prop find=TODO --prop bold=true --prop color=red

# Regex (regex=true)
officecli set slides.pptx '/slide[1]/shape[1]' --prop 'find=\d+%' --prop regex=true --prop color=red

# Replace text
officecli set slides.pptx / --prop find=Draft --prop replace=Final

# Replace + format
officecli set slides.pptx '/slide[1]/shape[1]' --prop find=TODO --prop replace=DONE --prop bold=true
```

Path controls scope: `/` (all slides), `/slide[N]`, `/slide[N]/shape[M]`, `/slide[N]/table[M]`, `/slide[N]/notes`

Supported run-level format properties: `bold`, `italic`, `color`, `size`, `font`, `underline`, `strike`, `superscript`, `subscript`, `charspacing`, `highlight`

## See Also

- [set](command-set) - Command syntax
- [PowerPoint Reference](powerpoint-reference) - All PowerPoint elements

---
*Based on OfficeCLI v1.0.64*
