# Word: Chart

Embedded chart with configurable type, data series, categories, and styling.

**Path:** `/chart[N]`

## Operations

- [add](word-chart-add) - Add embedded charts
- [set](word-chart-set) - Modify chart properties

## Chart types with dedicated pages

Excel, PowerPoint, and Word share the same OOXML chart engine
(`c:chartSpace`) and the same `ChartHelper` code. All type-specific
properties, variants, data formats, and styling knobs documented on
the Excel chart-type pages apply identically to Word charts.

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
- [bubble](excel-chart-bubble) — bubble scale, size-represents, XY + size
- [radar](excel-chart-radar) — polar grid, 3 radar styles
- [stock](excel-chart-stock) — OHLC candlestick, 3 or 4 series order
- [combo](excel-chart-combo) — multi-type overlay, dual axis
- [waterfall](excel-chart-waterfall) — bridge chart with colored bars
- [funnel](excel-chart-funnel) — cx extended chart, pipeline stages
- [treemap](excel-chart-treemap) — cx extended chart, nested rectangles
- [sunburst](excel-chart-sunburst) — cx extended chart, concentric rings
- [boxWhisker](excel-chart-boxwhisker) — cx extended chart, box plot
- [histogram](excel-chart-histogram) — cx extended chart with binning

The only Word-specific difference is the outer container: charts are
embedded as inline drawing elements in the document body, sized in EMU.

## get

```bash
officecli get report.docx /chart[1]
```

## query

```bash
officecli query report.docx "chart"
```

## remove

```bash
officecli remove report.docx /chart[1]
```

---
*Based on OfficeCLI v1.0.64*
