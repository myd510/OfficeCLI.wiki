# Word: Run - add

Add an inline text segment with character formatting to a paragraph.

**Parent:** `/body/p[N]`

## Properties

| Property | Default | Description |
|----------|---------|-------------|
| `text` | (empty) | Text content |
| `font`, `size`, `bold`, `italic`, `color` | - | Formatting |
| `underline` | - | `single`, `double`, `thick`, `dotted`, `dashed`, etc. |
| `strike` | - | Strikethrough |
| `highlight` | - | Highlight color |
| `caps`, `smallCaps` | - | Capitalization |
| `superscript`, `subscript` | - | Position |
| `shading`/`shd` | - | Background |
| `dstrike` | - | Double strikethrough (bool) |
| `vanish` | - | Hidden text (bool) |
| `outline` | - | Outline (bool) |
| `shadow` | - | Shadow (bool) |
| `emboss` | - | Emboss (bool) |
| `imprint` | - | Imprint (bool) |
| `noproof` | - | No spell check (bool) |
| `rtl` | - | Right-to-left (bool) |
| `kern` | - | Kerning activation threshold in half-points (e.g. `28` = 14pt). Bare integer, no `pt` suffix; range 0-3277; empty clears. |
| `font.hint` | - | Font slot hint (`rFonts/@hint`): `eastAsia`, `cs`, `default` — which slot to use for ambiguous CJK chars |
| `font.asciiTheme` | - | Theme font binding for the ascii slot: `minorHAnsi`, `majorHAnsi`, `minorEastAsia`, `majorEastAsia`, `minorBidi`, `majorBidi` |
| `font.hAnsiTheme` | - | Theme font binding for the hAnsi slot |
| `font.eaTheme` | - | Theme font binding for the East-Asia slot: `minorEastAsia`, `majorEastAsia`. Alias: `font.eastAsiaTheme` |
| `font.csTheme` | - | Theme font binding for the complex-script slot: `minorBidi`, `majorBidi` |
| `textOutline` | - | Text outline: `"WIDTHpt;COLOR"`, `none` (Word 2010+) |
| `textFill` | - | Text fill gradient: `"C1;C2[;ANGLE]"`, `"radial:C1;C2"`, or solid `COLOR` (Word 2010+) |
| `w14shadow` | - | Text shadow: `"COLOR[;BLUR[;ANGLE[;DIST[;OPACITY]]]]"`, `none` (Word 2010+) |
| `w14glow` | - | Text glow: `"COLOR[;RADIUS[;OPACITY]]"`, `none` (Word 2010+) |
| `w14reflection` | - | Text reflection: `tight`, `half`, `full`, `none` (Word 2010+) |

## Examples

```bash
# Add bold text to a paragraph
officecli add report.docx /body/p[1] --type run --prop text="important" --prop bold=true --prop color=FF0000

# Add superscript
officecli add report.docx /body/p[1] --type run --prop text="2" --prop superscript=true
```

---
*Based on OfficeCLI v1.0.64*
