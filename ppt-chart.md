# PowerPoint: Chart

Charts and graphs on slides.

**Path:** `/slide[N]/chart[M]`

## Operations

- [get](ppt-chart-get) - Returned attributes and output format

- [add](ppt-chart-add) - Add charts with data, series, and styling
- [set](ppt-chart-set) - Modify title, legend, data labels, position

## Chart types with dedicated pages

Excel and PowerPoint share the same OOXML chart engine (`c:chartSpace`)
and the same `ChartHelper` code. All type-specific properties,
variants, data formats, and styling knobs documented on the Excel
chart-type pages apply identically to PowerPoint charts.

- [column](excel-chart-column) — gap width, overlap, bar shape,
  stacked/percent/3D variants
- [bar](excel-chart-bar) — horizontal variant of column
- [line](excel-chart-line) — smooth curves, dash patterns, markers,
  drop lines, high-low lines, up-down bars, data tables, reference lines
- [pie](excel-chart-pie) — explosion, first slice angle, per-slice colors
- [doughnut](excel-chart-doughnut) — ring chart with hole size
- [area](excel-chart-area) — filled regions, stacked/percent/3D variants,
  gradient fill, transparency
- [scatter](excel-chart-scatter) — XY numeric axes, 5 scatter styles
  (marker, line, lineMarker, smooth, smoothMarker)
- [bubble](excel-chart-bubble) — bubble scale, size-represents
  (width/area), negative bubbles, XY + size data
- [radar](excel-chart-radar) — polar grid, 3 radar styles (standard,
  filled, marker)
- [stock](excel-chart-stock) — OHLC candlestick, high-low wicks,
  up/down bars, 3 or 4 series order
- [combo](excel-chart-combo) — multi-type overlay (column + line),
  combo split, per-series type assignment, dual axis
- [waterfall](excel-chart-waterfall) — bridge chart with
  increase/decrease/total colors, floating bar effect
- [funnel](excel-chart-funnel) — cx extended chart, pipeline stages
- [treemap](excel-chart-treemap) — cx extended chart, nested rectangles
- [sunburst](excel-chart-sunburst) — cx extended chart, concentric rings
- [boxWhisker](excel-chart-boxwhisker) — cx extended chart, statistical
  box plot
- [histogram](excel-chart-histogram) — cx extended chart with binning

The only PowerPoint-specific difference is the outer container: charts
are embedded in slide shapes (with `x`, `y`, `width`, `height` in EMU)
rather than worksheet drawing anchors (column/row units).

## get

```bash
officecli get slides.pptx /slide[1]/chart[1]
```

## query

```bash
officecli query slides.pptx "chart"
```

## remove

```bash
officecli remove slides.pptx /slide[1]/chart[1]
```

---
*Based on OfficeCLI v1.0.64*
