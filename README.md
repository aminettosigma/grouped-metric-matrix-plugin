# Grouped Metric Matrix — Sigma plugin

A single-file Sigma plugin that turns a plain table/pivot element into a "performance
drivers" matrix: rows grouped automatically by two attributes, metrics arranged into
named colour-coded groups, and a comparison (variance / % change / delta) inside every
cell.

Open `index.html` in a browser to see the reference layout rendered from built-in sample
data — no workbook needed (see **Local preview** below).

- **Host:** one static file. Netlify, S3, GitHub Pages — anything public over HTTPS.
- **Register in Sigma:** Administration → Account → Plugins → add the URL, then drop the
  plugin element on a page.
- **Dependencies:** React 18 UMD + `@sigmacomputing/plugin@1.2.0` UMD, both from unpkg.

## How it works

1. Build a normal Sigma **table or pivot** with 1–2 attribute columns and as many metric
   columns as you want (current period + prior period / budget / benchmark columns).
2. Point the plugin's **Source** at that element and switch on **Edit mode** in the
   editor panel.
3. Hit **Auto-fill from source**. It picks the first two attributes as the row grouping,
   adds every numeric column as a metric, guesses a number format from the column's Sigma
   format and name, and pairs any `… LY / prior / previous / budget / target / plan /
   forecast` column with its base metric as a **% change** comparison.
4. Click any header to refine it. Everything is edited in the plugin, not the panel:

   | Click | Opens |
   | --- | --- |
   | the title bar, or **Title & rows** | title, context chips, row attributes, ordering, totals, band + label colours, widths |
   | a group header (top row) | group name, sub-heading, header colour, cell colour |
   | a metric header | source column, group, label, aggregation, totals, number format, comparison, colours, width |
   | **Column groups** | add / edit / delete groups |
   | ◀ ▶ on a header | reorder that metric, or that whole group |
   | **JSON** | read or paste the whole layout — how you clone a matrix onto another element |

## What each piece does

**Rows.** Attribute 1 becomes the rotated vertical band, attribute 2 becomes the row
label, and the grouping/subtotals are derived from the data — no per-row configuration.
With a single attribute the matrix renders flat. Row order can follow the element, be
alphabetical, or be sorted by any metric in the matrix.

**Column groups.** A group spans the neighbouring metrics that belong to it, with a name,
an optional sub-heading (`All per customer metrics are divided by total customer count`
in the reference report) and its own header + cell colours. A metric's own colours
override its group's, so you can tint one column inside a group.

**Comparison.** Per metric, one of:

| Mode | What it shows |
| --- | --- |
| Show a variance column as-is | a pre-computed variance/pp column, formatted however you like |
| % change vs. a comparison column | `(value − comparison) ÷ comparison` |
| Difference vs. a comparison column | `value − comparison` |

Plus arrow on/off, whether up or down is the good direction (drives the green/red), the
label, and where it sits: under the value, beside it, or in **its own column** next to the
metric.

**Number format.** Per metric and per comparison: type (auto = the column's own Sigma
format, number, currency, percent ×100, **compact K/M/B/T**, **SI k/M/G/T**), decimals,
prefix, suffix, and a multiplier. Some recipes:

| Want | Type | Decimals | Prefix / Suffix | Multiply by |
| --- | --- | --- | --- | --- |
| `$132.3M` | Compact | 1 | `$` | 1 |
| `1.4G` | SI units | 1 | | 1 |
| `43.1%` from `0.431` | Percent | 1 | | 1 |
| `43.1%` from `43.1` | Number | 1 | suffix `%` | 1 |
| `▲1.0 pp` from a `0.010` difference | Number | 1 | suffix ` pp` | 100 |
| `$5.5M` from raw dollars, without compact | Currency | 1 | suffix `M` | 0.000001 |

**Totals.** A subtotal row per group (on by default) and an optional grand total. Each
metric decides how its own total is computed — sum of rows, average, **weighted average**
by another column (the right answer for penetration, per-customer and margin metrics),
min, max, re-aggregating the group's raw rows, or blank.

**Row clicks.** Bind `Row click → variable` / `→ group variable` / `→ action` in the
editor panel and clicking a row writes the attribute values and fires the action; click
again to clear.

## Gotchas worth knowing

- **Aggregation defaults to "First" on purpose.** Sigma hands a plugin the source
  element's *underlying* rows, not the grouped ones, so a metric that is already
  aggregated in the element repeats identically on every row of its group — summing it
  would multiply by the row count. Use Sum/Average only for genuinely row-level values.
- **One attribute merges duplicate labels.** Two different segments that share a row
  label collapse into one row, and "First" then takes whichever came first. Use two
  attributes, or an aggregation that matches the data.
- **Config lives in four text entries.** A single Sigma config text entry stops loading
  somewhere past ~6 KB, so the layout JSON is stripped down to non-default values and then
  split across `config`…`config4` (~16 KB of room; a 7-metric matrix is under 2 KB). The
  console warns if you ever exceed it.
- **Columns are auto-registered.** Any source column the layout references is added to the
  panel's `columns` entry automatically — Sigma only delivers data for declared columns.
- **Don't rename source columns and expect the matrix to follow.** Bindings are by column
  id; a deleted column shows as `—` until you repoint the metric.

## Local preview

`index.html` renders the reference layout from built-in sample data whenever it is opened
outside Sigma (top-level page) or with `?demo=1`:

```bash
cd plugins/grouped-metric-matrix && python3 -m http.server 8791
```

then open <http://localhost:8791/index.html?demo=1>. Edit mode is on in preview, so the
whole editor can be exercised without a workbook; nothing is persisted.

## Config shape

Stored as one JSON document (only non-default keys are written):

```json
{
  "title": "Customer Behavior & Performance Drivers",
  "titleBg": "#FFE100",
  "contextCols": ["BU"],
  "groupCol": "SEG",
  "rowCol": "CG",
  "groups": [
    { "id": "g1", "name": "Customer Group Metrics", "bg": "#f3c9c9", "cellBg": "#fae3e3" },
    { "id": "g2", "name": "Business Unit Metrics", "note": "All per customer metrics are divided by total customer count", "bg": "#d9d9d9" }
  ],
  "cols": [
    {
      "id": "c1", "col": "SH", "label": "Customer Share of Total Profit %",
      "group": "g1", "bg": "#fae3e3",
      "fmt": { "type": "percent", "decimals": 1 },
      "comp": { "mode": "delta", "col": "SHP", "fmt": { "type": "number", "decimals": 1, "suffix": " pp", "scale": 100 }, "good": "up" }
    },
    {
      "id": "c2", "col": "PN", "label": "Inside Store Customer Penetration",
      "group": "g2", "totalAgg": "wavg", "weightCol": "CN",
      "fmt": { "type": "percent", "decimals": 1 },
      "comp": { "mode": "pct", "col": "PNP" }
    }
  ]
}
```

Column keys: `col` (source column id), `label`, `group`, `agg`, `totalAgg`
(`sum|avg|wavg|min|max|raw|none`), `weightCol`, `fmt`, `comp`, `bg`, `headBg`, `fg`,
`align`, `width`, `hide`. Comparison keys: `mode` (`none|col|pct|delta`), `col`, `agg`,
`totalAgg`, `fmt`, `good` (`up|down|none`), `arrows`, `asColumn`, `inline`, `label`.
