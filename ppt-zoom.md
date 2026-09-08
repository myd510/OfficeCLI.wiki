# PowerPoint: Zoom

Slide zoom / summary zoom elements.

**Path:** `/slide[N]/zoom[M]`

## Operations

| Operation | Reference | Description |
|-----------|-----------|-------------|
| **add** | [PPT-Zoom-Add](ppt-zoom-add) | Insert a zoom element |
| **get** | - | Get zoom properties |
| **set** | - | Modify zoom properties |
| **query** | - | Find zoom elements |
| **remove** | - | Remove zoom element |

## Get

Returns the following attributes:

| Key | Type | Description |
|-----|------|-------------|
| `name` | string | Element name |
| `x` | integer | Horizontal position (EMU) |
| `y` | integer | Vertical position (EMU) |
| `width` | integer | Width (EMU) |
| `height` | integer | Height (EMU) |
| `target` | integer | Target slide number |
| `returnToParent` | boolean | Return to parent slide after zoom |
| `transitionDur` | integer | Transition duration (ms) |

## Set

| Property | Accepted Values | Description |
|----------|----------------|-------------|
| `target` / `slide` | slide number | Target slide number |
| `returntoparent` | bool | Return to parent slide after zoom |
| `transitiondur` | ms | Transition duration in ms |
| `x` | EMU or units | Horizontal position (cm/in/pt/px) |
| `y` | EMU or units | Vertical position |
| `width` | EMU or units | Width |
| `height` | EMU or units | Height |
| `name` | string | Element name |
| `image` / `path` / `src` / `cover` | file path | Custom thumbnail image |

## Query

Selector type: `zoom`

Supports text/name filtering.

```bash
officecli query pres.pptx "zoom"
officecli query pres.pptx 'zoom[name~=Summary]'
```

## Remove

Supported. Cleans up image relationships.

```bash
officecli remove pres.pptx /slide[1]/zoom[1]
```

## Example

```bash
officecli get pres.pptx /slide[1]/zoom[1]
```

---
*Based on OfficeCLI v1.0.64*
