# PowerPoint: Picture

Images on slides.

**Path:** `/slide[N]/picture[M]`

## Operations

- [get](ppt-picture-get) - Returned attributes and output format

- [add](ppt-picture-add) - Insert images with position and alt text
- [set](ppt-picture-set) - Modify position, size, cropping, replace image

## get

```bash
officecli get slides.pptx /slide[1]/picture[1]
```

## query

```bash
# All pictures
officecli query slides.pptx "picture"

# Pictures without alt text
officecli query slides.pptx "picture:no-alt"
```

## remove

```bash
officecli remove slides.pptx /slide[1]/picture[1]
```

---
*Based on OfficeCLI v1.0.64*
