# PowerPoint: Slide

Add, modify, reorder, and remove slides. Configure backgrounds, transitions, and advance timing.

**Path:** `/slide[N]`

## Operations

- [get](ppt-slide-get) - Returned attributes and output format

- [add](ppt-slide-add) - Add slides with layout, title, background
- [set](ppt-slide-set) - Modify background, transition, advance timing, notes

## get

```bash
officecli get slides.pptx /slide[1]
officecli get slides.pptx /slide[1] --depth 2
```

## remove

```bash
officecli remove slides.pptx /slide[3]
```

## move

```bash
# Reorder slides
officecli move slides.pptx /slide[3] --index 0
```

## copy

```bash
officecli add slides.pptx / --from /slide[1]
```

---
*Based on OfficeCLI v1.0.64*
