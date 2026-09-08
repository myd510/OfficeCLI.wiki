# Excel: Picture - get

Get picture properties.

**Path:** `/{SheetName}/picture[N]`

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `name` | string | Picture name |
| `alt` | string | Alternative text / description |
| `x` | string | X position (EMU or cm) |
| `y` | string | Y position |
| `width` | string | Width |
| `height` | string | Height |
| `rotation` | number | Rotation in degrees (rounded), readable (v1.0.136+ schema-doc fix — Get always supported it; the schema just under-claimed write-only) |
| `flip` | string | `h` / `v` / `both`, readable (v1.0.136+ schema-doc fix — same under-claim as `rotation`) |

## Examples

```bash
officecli get data.xlsx /Sheet1/picture[1]
officecli get data.xlsx /Sheet1/picture[1] --json
```

## See Also

- [Picture add](excel-picture-add) - Insert pictures
- [Picture set](excel-picture-set) - Modify pictures

---
*Based on OfficeCLI v1.0.137*
