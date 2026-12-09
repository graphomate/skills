---
name: writing-chartrix-xfl
description: >
  Use when writing, debugging, or explaining XFL scripts for the graphomate chartrix visual —
  data-driven highlights (auto-highlight max/min), coloring bars by value, adding or replacing
  labels, runtime annotations. Triggers: "XFL", "xflRules", "scripting in chartrix", or a snippet
  using this.viewModel or this.getData(). Use before writing or changing any chartrix script.
  Not for static chart configuration (use configuring-chartrix-pbip) or graphomate matrix
  scripts (use writing-matrix-cfl).
---

# graphomate chartrix – XFL Scripting Skill

XFL is a JavaScript dialect executed inside graphomate chartrix at render time. Each script
runs in an environment where `this` exposes the full API. The script manipulates `viewModel`
items (visual elements like bars, labels, lines) or creates new ones.

> **Full API reference**: see `references/api.md`
> **SemanticType catalogue**: see `references/semantic-types.md`
> **Code patterns & examples**: see `references/patterns.md`
> **Config → Element → SemanticType overview**: see `references/elements.md`
> **Field-tested findings (read before coloring bars, separating series or moving bars/labels)**: see section *Empirically confirmed behaviour* below

## When not to use this skill

- **Static chart setup** (scenarios, chart types, fixed highlights between named members, separators, value formats) → use the **configuring-chartrix-pbip** skill. XFL only acts on elements that the chartrix config creates.
- **Scripts for the graphomate matrix** (`cell.…` API, `cflRules`) → use the **writing-matrix-cfl** skill.

---

## How XFL scripts are stored in visual.json

XFL scripts live in the `xflRules` property. In `visual.json`, this is stored as a stringified
JSON array — same escaping rules as all other chartrix properties:

```json
"InputOutput": [{ "properties": {
  "xflRules": { "expr": { "Literal": { "Value": "'[{\"enabled\":true,\"name\":\"My Rule\",\"script\":\"...\"}]'" } } },
  "xflVariables": { "expr": { "Literal": { "Value": "'[{\"key\":\"threshold\",\"value\":\"1000\"}]'" } } }
}}]
```

**XflRule shape:**
```json
{ "enabled": true, "name": "descriptive name", "script": "// JS code here" }
```

**XflVariable shape** — read in scripts via `this.getXflVariable("key")`:
```json
{ "key": "myThreshold", "value": "5000" }
```

Multiple rules are supported and run in array order. Disable a rule by setting `"enabled": false`.

---

## The `this` API — quick reference

| Method / Property | Returns | Purpose |
|---|---|---|
| `this.viewModel` | `ViewItem[]` | All rendered elements |
| `this.bars` | `Rect[]` | Pre-filtered: bars only |
| `this.labels` | `Label[]` | Pre-filtered: labels only |
| `this.dataMarks` | `ViewItem[]` | Pre-filtered: data marks |
| `this.lines` | `Line[]` | Pre-filtered: lines only |
| `this.getData()` | `CartesianSplitView` | Raw data (series → cells) |
| `this.getDataMetrics()` | `DataMetrics` | Pre-computed min/max statistics |
| `this.getProperties()` | `ChartrixProperties` | All chart config properties |
| `this.getXflVariable(name)` | `unknown` | Read an XflVariable by key |
| `this.getDataPoint(seriesIdx, catIdx)` | `DataPoint \| undefined` | Single data point by index |
| `this.createFilterByCategoryAddress(subset)` | `ViewItemFilter` | Filter function matching by category address (incl. axis labels) |
| `this.createFilterByAddress(subset)` | `ViewItemFilter` | Filter function matching by series address |
| `this.createFilterByDataValue(predicate)` | `ViewItemFilter` | Filter function matching by data value |
| `this.createLabel(text, x, y, ref?)` | `Label` | Create new label element |
| `this.createRect(x, y, w, h, ref?)` | `Rect` | Create new rectangle |
| `this.createCircle(x, y, r, ref?)` | `Circle` | Create new circle |
| `this.createImage(url, x, y, w, h, ref?)` | `Image` | Create new image element |
| `this.createWedge(x, y, w, h, ref?)` | `Wedge` | Create new wedge marker |

> Full API details and data structure shapes → `references/api.md`

---

## ViewItem — writable properties

Every element in `viewModel` is a `ViewItem`. The most commonly mutated properties in XFL:

```typescript
viewItem.semanticType          // SemanticType enum string — for identification
viewItem.key                   // string — unique ID, useful for matching
viewItem.x.scaledValue.dataPoint      // DataPoint — X-axis anchor
viewItem.x.scaledValue.zeroReference  // DataPoint — X-axis zero/origin anchor
viewItem.y.scaledValue.dataPoint      // DataPoint — Y-axis anchor
viewItem.y.scaledValue.zeroReference  // DataPoint — Y-axis zero/origin anchor
viewItem.styles                // SerializedStyles (CSS-in-JS) — visual overrides
viewItem.text                  // string — label text (Label items only)
viewItem.color                 // string — color (Label, Line items) AND fill of DATA_BAR (confirmed)
viewItem.rowIndex              // number — data row; for DATA_BAR observed = CATEGORY (see below)
viewItem.columnIndex           // number — data column; for DATA_BAR observed = SERIES (see below)
viewItem.zIndex                // number — rendering order
```

Absolute pixel helpers (read-only):
```javascript
viewItem.getAbsoluteXPosition()   // left edge in px
viewItem.getAbsoluteYPosition()   // top edge in px
viewItem.getAbsoluteWidth()       // width in px
viewItem.getAbsoluteHeight()      // height in px
```

---

## Empirically confirmed behaviour (from real reports)

These points were verified by a user in Power BI and override older guidance where they differ.

| Topic | What works | What did NOT work / pitfall |
|---|---|---|
| **Bar fill color** | `bar.color = "#E3000F"` | `bar.styles = {…"fill: … !important"}` had no visible effect on `DATA_BAR` |
| **Series vs. category** | For `DATA_BAR`: `columnIndex` = series, `rowIndex` = category. Most robust: parse `bar.key` with `/catIndex(\d+):serIndex:(\d+)/` | Using `rowIndex` as series index → shading ran along the categories |
| **Bar value** | `(bar.y?.scaledValue?.dataPoint ?? bar.x?.scaledValue?.dataPoint)?.value` | – |
| **Exclude deviation charts** | Collect keys from `deviationCalculations[].deviationMemberKey/relationId` and `charts[]` with `displayMode !== "BASE"` (`relationId`, `subchartKey`); skip bars whose `key`/`address` contains one. Properties may arrive as JSON strings → `JSON.parse` defensively | `this.bars` contains the bars of ALL subcharts incl. deviation charts |
| **Move/resize bars** | `bar.addStyles({ name, styles: "width: Npx; transform: translateX(Dpx);" })` (columns) or `height`/`translateY` (bars). Read all geometry with `getAbsolute*()` BEFORE changing anything | – |
| **Order of overlapping series** | Sort bars of a category by their original visual position (`center`), not by `serIndex` | Sorting by `serIndex` flipped bars that were on the right to the left |
| **Value labels after moving bars** | Re-anchor each label on its own bar via `label.addStyles({ styles: "transform: translate(dx, dy)" })` (centre above column / right of bar end; mirror for negatives) | Shifting labels only by the bar-centre delta: chartrix places labels of overlapping series *beside* the group, so they kept floating away after bars got narrower |
| **Manual label offsets** | Per-series variables (`labelDx<n>`, `labelDy<n>`, n = serIndex), applied AFTER collision resolution | A global offset moves all series in parallel; an offset applied BEFORE collision resolution gets partly or fully undone |
| **Numeric XFL variables** | `parseFloat(String(v).replace("%","").replace(",","."))` + `Number.isFinite` | `Number(v) \|\| default` turns a legitimate `0` into the default |

Still unverified: which reference point `getAbsoluteYPosition()` returns for labels (top edge assumed;
if labels sit one line off, correct via `labelDy`). FC (hatched) bars may look semi-transparent when
another bar lies behind them — the hatch gaps are transparent; this was a hypothesis, not confirmed.

Complete scripts for these cases → `references/patterns.md`, Patterns 10–11 (Pattern 11's last change —
per-series label offsets applied after collision resolution — was not yet confirmed by the user).

---

## getData() data structure

```
CartesianSplitView
  .data: CartesianDataRow[]         ← one per series (row)
    [i]: CartesianDataRow
      .cellRepresentingDataPoint: DataPoint   ← the row-level aggregate
      [j]: CartesianDataCell                  ← individual cells
        .cellRepresentingDataPoint: DataPoint
          .value: number
          .formattedValue: string
          ... (address, etc.)
```

**Access pattern used in the AutoHighlight example:**
```javascript
const series0 = this.getData().data[0];       // first series
const cell = series0[2];                       // third category
const dp = cell.cellRepresentingDataPoint;     // the DataPoint
dp.value                                       // numeric value
```

---

## Workflow: writing an XFL script

1. **Understand what should change** — identify which `SemanticType`(s) to target.
   See `references/semantic-types.md` for the full list with descriptions.

2. **Access the data** — use `this.getData()` for raw values or `this.getDataMetrics()`
   for pre-computed statistics (min, max, per series, per category).

3. **Iterate `this.viewModel`** — use `forEach` with a `switch` on `semanticType` or
   filter helpers (`this.bars.filter(...)`) for targeted access.

4. **Mutate or create** — modify existing `viewItem` properties in-place, or call
   `this.createLabel(...)` etc. to add new elements. New elements are automatically
   added to the viewModel.

5. **Test in chartrix** — paste the script into the XFL editor and observe the result.

> Code patterns for common tasks → `references/patterns.md`

**Script style that worked well with users:** make every tunable value an XFL variable with a sensible default,
add a `debug` variable that logs key geometry/indices to the console, and log a one-line summary
(how many elements were changed / skipped / unmatched). This makes remote troubleshooting possible.
