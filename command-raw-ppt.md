# raw / raw-set - PowerPoint (.pptx)

Raw XML operations for PowerPoint documents.

## Available Parts

| Part Path | Description | Supported Commands |
|-----------|-------------|-------------------|
| `/` or `/presentation` | Presentation root XML | `raw`, `raw-set` |
| `/slide[N]` | Slide XML (1-based) | `raw`, `raw-set` |
| `/slideMaster[N]` | Slide master XML | `raw-set` only |
| `/slideLayout[N]` | Slide layout XML | `raw-set` only |
| `/noteSlide[N]` | Notes page XML | `raw-set` only |

## XPath Namespace Prefixes

| Prefix | Namespace | Description |
|--------|-----------|-------------|
| `p` | PresentationML | Main PowerPoint namespace (slides, shapes) |
| `a` | DrawingML | Drawing elements (text, fills, geometry) |
| `r` | Relationships | Relationship references |
| `c` | Charts | Chart elements |

## raw Examples

```bash
# View presentation root
officecli raw slides.pptx /presentation

# View slide XML
officecli raw slides.pptx /slide[1]
```

## raw-set Examples

```bash
# Modify slide master XML
officecli raw-set slides.pptx /slideMaster[1] \
  --xpath "//p:cSld" \
  --action append \
  --xml '<p:sp><p:nvSpPr><p:cNvPr id="99" name="Custom"/><p:cNvSpPr/><p:nvPr/></p:nvSpPr></p:sp>'

# Modify slide layout XML
officecli raw-set slides.pptx /slideLayout[1] \
  --xpath "//p:cSld" \
  --action append \
  --xml '<p:sp><p:nvSpPr><p:cNvPr id="99" name="Custom"/><p:cNvSpPr/><p:nvPr/></p:nvSpPr></p:sp>'

# Replace text in first paragraph of a shape
officecli raw-set slides.pptx /slide[1] \
  --xpath "//p:txBody/a:p[1]" \
  --action replace \
  --xml '<a:p><a:r><a:rPr lang="en-US" dirty="0"/><a:t>New text</a:t></a:r></a:p>'

# Remove all animations from a slide
officecli raw-set slides.pptx /slide[1] \
  --xpath "//p:timing" \
  --action remove

# Add a transition to a slide
officecli raw-set slides.pptx /slide[1] \
  --xpath "//p:cSld" \
  --action insertAfter \
  --xml '<p:transition spd="med"><p:fade/></p:transition>'

# Set shape fill color
officecli raw-set slides.pptx /slide[1] \
  --xpath "//p:sp[1]//a:solidFill/a:srgbClr" \
  --action setattr \
  --xml "val=FF0000"

# Remove speaker notes from a slide
officecli raw-set slides.pptx /noteSlide[1] \
  --xpath "//p:txBody/a:p" \
  --action replace \
  --xml '<a:p><a:endParaRPr/></a:p>'

# Add a shape to slide via raw XML
officecli raw-set slides.pptx /slide[1] \
  --xpath "//p:spTree" \
  --action append \
  --xml '<p:sp><p:nvSpPr><p:cNvPr id="99" name="RawShape"/><p:cNvSpPr/><p:nvPr/></p:nvSpPr><p:spPr><a:xfrm><a:off x="914400" y="914400"/><a:ext cx="3657600" cy="1828800"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></p:spPr><p:txBody><a:bodyPr/><a:p><a:r><a:t>Raw shape</a:t></a:r></a:p></p:txBody></p:sp>'
```

## add-part Examples

```bash
# Create a new chart part on a slide
officecli add-part slides.pptx /slide[1] --type chart
# Returns: relId=rId4, partPath=/ppt/charts/chart1.xml
```

## See Also

- [raw](command-raw) - Command syntax
- [PowerPoint Reference](powerpoint-reference) - All PowerPoint elements

---
*Based on OfficeCLI v1.0.64*
