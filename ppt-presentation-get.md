# PowerPoint: Presentation - get

Get presentation-level properties and metadata.

**Path:** `/`

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `slideWidth` | string | Slide width (EMU) |
| `slideHeight` | string | Slide height (EMU) |
| `slideSize` | string | Preset name (`widescreen`, `standard`, `16:10`, `a4`, `a3`, `letter`, `b4`, `b5`, `custom`, etc.) |
| `defaultFont` | string | Default theme font |
| `title` | string | Presentation title |
| `author` | string | Author / creator |
| `subject` | string | Subject |
| `keywords` | string | Keywords |
| `description` | string | Description |
| `category` | string | Category |
| `lastModifiedBy` | string | Last modified by |
| `revision` | string | Revision number |
| `created` | string | Creation date (ISO 8601) |
| `modified` | string | Last modified date (ISO 8601) |
| `extended.application` | string | Application identifier from `docProps/app.xml` (e.g. "Microsoft PowerPoint") |
| `extended.applicationVersion` | string | AppVersion field from `docProps/app.xml` |
| `extended.totalTime` | number | TotalTime field (minutes) from `docProps/app.xml` |
| `extended.pages` | number | Pages count from `docProps/app.xml` |
| `extended.words` | number | Words count from `docProps/app.xml` |
| `extended.characters` | number | Characters count from `docProps/app.xml` |
| `extended.paragraphs` | number | Paragraphs count from `docProps/app.xml` |
| `extended.lines` | number | Lines count from `docProps/app.xml` |
| `theme.name` | string | Theme display name (`a:theme/@name`) |
| `theme.colorScheme` | string | Color scheme name (`a:clrScheme/@name`) |
| `theme.fontScheme` | string | Font scheme name (`a:fontScheme/@name`) |
| `theme.formatScheme` | string | Format scheme name (`a:fmtScheme/@name`) |
| `theme.color.<slot>` | color | Theme color slot read-back (`dk1`, `dk2`, `lt1`, `lt2`, `accent1`-`accent6`, `hlink`, `folHlink`) as `#RRGGBB` or scheme reference |
| `theme.font.major.eastAsia` | string | Major (heading) East Asian typeface |
| `theme.font.minor.eastAsia` | string | Minor (body) East Asian typeface |

Children include all slides with their shape counts.

## Examples

```bash
officecli get slides.pptx /
officecli get slides.pptx / --depth 1 --json
```

## See Also

- [Presentation set](ppt-presentation-set) - Modify presentation properties
- [PowerPoint Reference](powerpoint-reference) - All PPT elements

---
*Based on OfficeCLI v1.0.64*
