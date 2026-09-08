# Excel: Chart

Embedded charts for data visualization.

**Path:** `/{SheetName}/chart[N]`

## Operations

- [get](excel-chart-get) - Returned attributes and output format

- [add](excel-chart-add) - Add a chart (column, bar, line, pie, combo, etc.)
- [set](excel-chart-set) - Modify chart title, type, legend, and size

## Chart types with dedicated pages

Charts fall into two families with substantially different vocabularies:
**regular cChart** (column / bar / line / pie / area / scatter / bubble /
radar / stock / combo / waterfall) and **extended cx:chart** (histogram /
funnel / treemap / sunburst / boxWhisker). The shared vocabulary lives in
[add](excel-chart-add) and [set](excel-chart-set), but each type also has
type-specific knobs that deserve their own page.

- [column](excel-chart-column) — gap width, overlap, bar shape,
  invert-if-negative, stacked/percent/3D variants
- [bar](excel-chart-bar) — horizontal variant of column, same properties
- [line](excel-chart-line) — smooth curves, dash patterns, markers (10
  shapes), drop lines, high-low lines, up-down bars, data tables,
  reference lines, log scale, reversed axis, dual axis, 3D variant
- [pie](excel-chart-pie) — explosion, first slice angle, per-slice
  colors, percentage labels, 3D variant
- [doughnut](excel-chart-doughnut) — ring chart with hole size,
  explosion, per-slice colors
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
- [funnel](excel-chart-funnel) — cx extended chart, progressive narrowing
  bars for pipeline/conversion stages
- [treemap](excel-chart-treemap) — cx extended chart, nested rectangles
  with proportional areas (`parentLabelLayout`)
- [sunburst](excel-chart-sunburst) — cx extended chart, concentric ring
  segments for hierarchical data
- [boxWhisker](excel-chart-boxwhisker) — cx extended chart, statistical
  box plot with quartiles, whiskers, outliers (`quartileMethod`)
- [histogram](excel-chart-histogram) — cx extended chart with binning
  (`binCount` / `binSize` / `underflowBin` / `overflowBin` /
  `intervalClosed`) plus the full cx styling vocabulary

## get

```bash
officecli get data.xlsx /Sheet1/chart[1]
officecli get data.xlsx /Sheet1/chart[2]
```

## remove

```bash
officecli remove data.xlsx /Sheet1/chart[1]
```

---
*Based on OfficeCLI v1.0.64*
