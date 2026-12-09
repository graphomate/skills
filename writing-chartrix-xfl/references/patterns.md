# XFL Code Patterns & Examples

## Pattern 1: Auto-highlight between min and max of series 1
*(The reference script — annotated)*

This is the canonical example. It dynamically spans the highlight element between
the highest and lowest value of the first data series.

```javascript
// 1. Get all cells of series 0 (index 0 = first series)
const series1Data = this.getData().data[0];

// 2. Find the max data point using reduce
const maxDataPoint = series1Data.reduce((maxDataPoint, currentCell) => {
  const currentDatapoint = currentCell.cellRepresentingDataPoint;
  if (maxDataPoint === undefined) return currentDatapoint;
  if (maxDataPoint.value > currentCell.cellRepresentingDataPoint.value) return maxDataPoint;
  return currentDatapoint;
}, series1Data[0].cellRepresentingDataPoint);

// 3. Find the min data point
const minDataPoint = series1Data.reduce((minDataPoint, currentCell) => {
  const currentDatapoint = currentCell.cellRepresentingDataPoint;
  if (minDataPoint === undefined) return currentDatapoint;
  if (minDataPoint.value < currentCell.cellRepresentingDataPoint.value) return minDataPoint;
  return currentDatapoint;
}, series1Data[0].cellRepresentingDataPoint);

// 4. Format the label text (absolute + percent deviation)
const divValue = new Intl.NumberFormat("en-GB", {
  notation: "compact", compactDisplay: "short",
  maximumFractionDigits: 1, minimumFractionDigits: 1,
}).format(maxDataPoint.value - minDataPoint.value);

const divValuePerc = new Intl.NumberFormat("de-DE", {
  style: "percent", signDisplay: "exceptZero",
  maximumFractionDigits: 1, minimumFractionDigits: 1,
}).format((maxDataPoint.value - minDataPoint.value) / minDataPoint.value);

const labelText = `${divValue}\n${divValuePerc}`;

// 5. Mutate the highlight view items
this.viewModel.forEach((viewItem) => {
  switch (viewItem.semanticType) {
    case "HIGHLIGHT_DELTA_LINE":
      // The delta line spans from minDataPoint to maxDataPoint
      viewItem.x.scaledValue.dataPoint = minDataPoint;
      viewItem.x.scaledValue.zeroReference = maxDataPoint;
      viewItem.y.scaledValue.dataPoint = minDataPoint;
      viewItem.y.scaledValue.zeroReference = maxDataPoint;
      break;
    case "HIGHLIGHT_LABEL":
      // Same positioning as the line, plus the text
      viewItem.x.scaledValue.dataPoint = minDataPoint;
      viewItem.x.scaledValue.zeroReference = maxDataPoint;
      viewItem.y.scaledValue.dataPoint = minDataPoint;
      viewItem.y.scaledValue.zeroReference = maxDataPoint;
      viewItem.text = labelText;
      break;
    case "HIGHLIGHT_CONNECTOR":
      // Two connectors: one at source (min), one at target (max)
      if (viewItem.key.startsWith("highlight:line:connector:target")) {
        viewItem.x.scaledValue.dataPoint = maxDataPoint;
        viewItem.y.scaledValue.dataPoint = maxDataPoint;
      } else {
        viewItem.x.scaledValue.dataPoint = minDataPoint;
        viewItem.y.scaledValue.dataPoint = minDataPoint;
      }
      break;
  }
});
```

**Prerequisite**: A `highlights` entry must exist in `visual.json` (even with placeholder
addresses). The XFL script overrides the positions at runtime. If no highlight config
exists, there are no HIGHLIGHT_* viewItems to manipulate.

---

## Pattern 2: Conditional bar coloring

Color positive bars green, negative red. Set the fill via `bar.color` — `styles` with `fill` had
no visible effect on `DATA_BAR` in practice. For a full threshold/traffic-light version see Pattern 10.

```javascript
this.bars.forEach(bar => {
  if (bar.semanticType !== "DATA_BAR") return;
  const value = (bar.y?.scaledValue?.dataPoint ?? bar.x?.scaledValue?.dataPoint)?.value;
  if (value == null || isNaN(value)) return;
  bar.color = value > 0 ? IbcsColors.GREEN : IbcsColors.RED;
});
```

---

## Pattern 3: Highlight local extrema (max per series)

Color the highest bar in each series using pre-computed extremas:

```javascript
const extremas = this.getDataMetrics().extremasPerSeries;

this.bars.forEach(bar => {
  if (bar.semanticType !== "DATA_BAR") return;
  const r = bar.rowIndex;
  const c = bar.columnIndex;
  if (r === undefined || c === undefined) return;

  // NOTE: for DATA_BAR rowIndex was observed to be the category and columnIndex the series —
  // verify the index order of extremasPerSeries for your chart before relying on this.
  if (extremas[r]?.[c]?.isLocalMax) {
    bar.color = IbcsColors.BLUE;
  }
});
```

---

## Pattern 4: Add custom annotation labels

Add a "▲ Max" label above the highest bar:

```javascript
const series0 = this.getData().data[0];

// Find max data point
let maxDp = series0[0].cellRepresentingDataPoint;
let maxBar = null;

this.bars.forEach(bar => {
  if (bar.semanticType !== "DATA_BAR" || bar.rowIndex !== 0) return;
  const dp = bar.dataPoint?.cellRepresentingDataPoint;
  if (dp && dp.value >= maxDp.value) {
    maxDp = dp;
    maxBar = bar;
  }
});

if (maxBar) {
  // Create label relative to the max bar
  const label = this.createLabel("▲ Max", 0, -15, maxBar);
  label.color = IbcsColors.BLUE;
}
```

---

## Pattern 5: Filter by address (scenario-specific coloring)

Color only the "Budget" bars differently:

```javascript
const isBudget = this.createFilterByAddress({ "Datenquelle.Version": ["Budget"] });

this.bars.filter(isBudget).forEach(bar => {
  bar.styles = { name: "xfl", styles: `fill: transparent; stroke: ${IbcsColors.DARK_GREY}; stroke-width: 2px;` };
});
```

---

## Pattern 6: Read XflVariable for configurable threshold

```javascript
// In xflVariables: { key: "highlightThreshold", value: "50000" }
const threshold = Number(this.getXflVariable("highlightThreshold")) || 0;

this.bars.forEach(bar => {
  if (bar.semanticType !== "DATA_BAR") return;
  const value = bar.dataPoint?.cellRepresentingDataPoint?.value;
  if (value !== undefined && value > threshold) {
    bar.color = IbcsColors.BLUE;
  }
});
```

---

## Pattern 7: Modify value label text

Append a unit or change formatting of existing value labels:

```javascript
this.labels.forEach(label => {
  if (label.semanticType !== "VALUE_LABEL_BAR") return;
  if (label.text) {
    label.text = label.text + " k€";
  }
});
```

---

## Pattern 8: Auto-highlight between max values of two different series

Useful for showing spread between AC and BU at their respective peaks:

```javascript
const data = this.getData().data;
const series0 = data[0];  // e.g. Actual
const series1 = data[1];  // e.g. Budget

const getMax = (series) => series.reduce((max, cell) => {
  const dp = cell.cellRepresentingDataPoint;
  return (max === undefined || dp.value > max.value) ? dp : max;
}, undefined);

const maxAC = getMax(series0);
const maxBU = getMax(series1);

this.viewModel.forEach(viewItem => {
  switch (viewItem.semanticType) {
    case "HIGHLIGHT_DELTA_LINE":
    case "HIGHLIGHT_LABEL":
      viewItem.x.scaledValue.dataPoint = maxBU;
      viewItem.x.scaledValue.zeroReference = maxAC;
      viewItem.y.scaledValue.dataPoint = maxBU;
      viewItem.y.scaledValue.zeroReference = maxAC;
      if (viewItem.semanticType === "HIGHLIGHT_LABEL") {
        const diff = maxAC.value - maxBU.value;
        viewItem.text = new Intl.NumberFormat("de-DE", {
          notation: "compact", maximumFractionDigits: 1
        }).format(diff);
      }
      break;
    case "HIGHLIGHT_CONNECTOR":
      const isTarget = viewItem.key.startsWith("highlight:line:connector:target");
      viewItem.x.scaledValue.dataPoint = isTarget ? maxAC : maxBU;
      viewItem.y.scaledValue.dataPoint = isTarget ? maxAC : maxBU;
      break;
  }
});
```

---

## Pattern 9 (open limitation): centering a highlight label — nothing tried works reliably

`HIGHLIGHT_LABEL` is documented as "positioned like HIGHLIGHT_DELTA_LINE" (`x/y.scaledValue.dataPoint`
+ `zeroReference`). In practice, none of the following reliably centered the label text on the
delta line:

1. **Synthetic midpoint `DataPoint`** (`dataPoint = zeroReference = average of min/max`) — anchor
   point looked plausible but the rendered text still sat offset toward one side.
2. **Custom `createLabel()` anchored to the delta line**, offset by half the line's own
   `getAbsoluteWidth()`/`getAbsoluteHeight()` — anchors on the line's midpoint correctly, but the
   label's *own* text box still grows off to one side from that anchor (not centered on itself).
3. **Reading the new label's own `getAbsoluteWidth()`/`getAbsoluteHeight()` right after
   `createLabel()`, to compensate for its own box** — **crashes the whole visual**:
   `Uncaught TypeError: Cannot read properties of undefined (reading 'getDataLength')` at
   `Label.getAbsoluteWidth`. A freshly created element isn't mounted/measured yet within the same
   script execution — don't call geometry getters on same-run-created elements.
4. **CSS centering via `styles`** (`text-anchor: middle; dominant-baseline: middle`) — did not
   visibly change the label position. Also confirmed here: the `css` tag function is **not**
   globally available in this sandbox (`css is not defined`), contradicting the `api.md` styling
   section — use the plain-object form instead: `label.styles = { name: "xfl", styles: "..." }`.
   Even with that fix, the text-anchor styling had no visible centering effect on `HIGHLIGHT_LABEL`
   text specifically — unclear whether `text-anchor`/`dominant-baseline` are respected on Label
   elements at all in this renderer.

**Net result**: reliably centering a highlight label's text is currently unsolved. If you need
this, the pragmatic workaround is to accept the offset, or fall back to a fixed/tuned pixel nudge
for the specific chart layout at hand rather than a general solution. Revisit if graphomate ships
an explicit centering property, or worth raising as a feature request.

---

## Pattern 10: Traffic-light coloring by thresholds, deviation charts excluded, darker shade per series

*Field-tested.* Colors bars red above 100 %, green between 90 % and 100 %, yellow below 90 %.
Bars of deviation charts keep their IBCS colors. When several series lie behind each other in a
category, every series after the first gets a progressively darker shade so they stay distinguishable.

Key lessons baked in: `bar.color` (not `styles`), series = `columnIndex` (not `rowIndex`),
deviation bars detected via their deviation member keys.

```javascript
// Traffic-light bar colors by threshold, base/sub charts only, darker shade per series
// XFL variables: thresholdUpper (default 1.0), thresholdLower (default 0.9), shadeStep (default 0.15)
// Values are expected as decimals (105 % = 1.05); use 100/90 if the measure delivers 105.

const num = (key, fallback) => {
  const v = parseFloat(this.getXflVariable(key));
  return isNaN(v) ? fallback : v;
};
const upper     = num("thresholdUpper", 1.0);
const lower     = num("thresholdLower", 0.9);
const shadeStep = num("shadeStep", 0.15);
const shadeMax  = 0.6;

const COLOR_ABOVE  = "#E3000F";  // > upper
const COLOR_TARGET = "#2E9E3E";  // lower … upper
const COLOR_BELOW  = "#F5C400";  // < lower

const darken = (hex, amount) => {
  const h = hex.replace("#", "");
  const f = 1 - Math.min(Math.max(amount, 0), 1);
  const ch = (i) => Math.round(parseInt(h.substr(i, 2), 16) * f).toString(16).padStart(2, "0");
  return "#" + ch(0) + ch(2) + ch(4);
};

// Exclude deviation bars via their deviation member / relation keys
const asArray = (v) => {
  if (typeof v === "string") { try { v = JSON.parse(v); } catch (e) { return []; } }
  return Array.isArray(v) ? v : [];
};
const props = this.getProperties() || {};
const devKeys = new Set();
asArray(props.deviationCalculations).forEach(d => {
  if (d.deviationMemberKey) devKeys.add(String(d.deviationMemberKey));
  if (d.relationId)         devKeys.add(String(d.relationId));
});
asArray(props.charts).filter(c => c.displayMode === "DEVIATION").forEach(c => {
  if (c.relationId)  devKeys.add(String(c.relationId));
  if (c.subchartKey) devKeys.add(String(c.subchartKey));
});
const isDeviation = (dp) => {
  if (!dp || devKeys.size === 0) return false;
  const addr = JSON.stringify(dp.address ?? dp);
  for (const k of devKeys) if (addr.includes(k)) return true;
  return false;
};

const getDp = (bar) => bar.y?.scaledValue?.dataPoint ?? bar.x?.scaledValue?.dataPoint;
const targetBars = this.bars.filter(bar => !isDeviation(getDp(bar)));

// Series = columnIndex (rowIndex is the CATEGORY in this context!)
const seriesRank = new Map(
  [...new Set(targetBars.map(b => b.columnIndex))].sort((a, b) => a - b).map((c, rank) => [c, rank])
);

targetBars.forEach(bar => {
  const value = getDp(bar)?.value;
  if (value == null || isNaN(value)) return;
  const base = value > upper ? COLOR_ABOVE : value >= lower ? COLOR_TARGET : COLOR_BELOW;
  const rank = seriesRank.get(bar.columnIndex) ?? 0;
  bar.color = darken(base, Math.min(rank * shadeStep, shadeMax));   // bar.color, NOT styles fill
});
```

```json
[{ "key": "thresholdUpper", "value": "1.0" },
 { "key": "thresholdLower", "value": "0.9" },
 { "key": "shadeStep",      "value": "0.15" }]
```

Exact boundaries (100 %, 90 %) count as green; swap `>`/`>=` to change that.

---

## Pattern 11: Control bar overlap and width, re-anchor value labels (base chart only)

*Field-tested in iterations.* Controls how much the series bars of a category overlap
(`barOverlap` 100 = on top of each other, 0 = side by side), keeps the original bar width
(or sets it via `barWidth`), keeps each category centred where it was, leaves deviation charts
untouched and re-anchors every value label on its own bar.

Why the label part is needed: with overlapping series chartrix puts the label of the lower bar
*beside* the bar group. Shifting labels only by the bar movement leaves them floating once bars get
narrower. The script therefore computes a target position per label (centre above a column / right
of a bar end, mirrored for negative values), pushes colliding labels of the same category apart
towards their own bar, and only then applies optional per-series manual offsets.

```javascript
// Bar overlap, bar width and label placement – Base Chart only
// XFL variables (all optional):
//   barOverlap   0–100  (100 = bars fully on top of each other, 0 = directly side by side), default 50
//   barWidth     "100" = original width (default), "80" = 80 %, "12px" = fixed pixel width
//   reverseOrder "true" = reverse the visual series order
//   barDirection "column" | "bar" – overrides the auto-detection
//   labelGap / labelDx / labelDy          – global label offsets (px)
//   labelGap<n> / labelDx<n> / labelDy<n> – per-series offsets, n = serIndex from the bar key
//   skipKeys     comma-separated extra keys to exclude (e.g. a deviation relationId)
//   debug        "true" = console output

const readNum = (key, fallback) => {
  const v = parseFloat(String(this.getXflVariable(key) ?? "").replace("%", "").replace(",", "."));
  return Number.isFinite(v) ? v : fallback;              // NOT `|| fallback` – 0 must stay 0
};
const perSer = (base, ser, fallback) => readNum(`${base}${ser}`, readNum(base, fallback));

const overlap  = Math.min(Math.max(readNum("barOverlap", 50), 0), 100) / 100;
const widthRaw = String(this.getXflVariable("barWidth") ?? "").trim().toLowerCase();
const widthPx  = widthRaw.endsWith("px") ? parseFloat(widthRaw) : NaN;
const widthPct = Number.isFinite(widthPx) ? NaN : readNum("barWidth", 100) / 100;
const reverse  = this.getXflVariable("reverseOrder") === "true";
const override = String(this.getXflVariable("barDirection") || "").toLowerCase();
const debug    = this.getXflVariable("debug") === "true";

// 0) Collect keys of all non-base charts (deviations) so they stay untouched
const asArray = (v) => {
  if (typeof v === "string") { try { v = JSON.parse(v); } catch (e) { return []; } }
  return Array.isArray(v) ? v : [];
};
const props    = this.getProperties() || {};
const skipKeys = new Set(
  String(this.getXflVariable("skipKeys") || "").split(",").map(s => s.trim()).filter(Boolean)
);
asArray(props.deviationCalculations).forEach(d => {
  if (d.deviationMemberKey) skipKeys.add(String(d.deviationMemberKey));
  if (d.relationId)         skipKeys.add(String(d.relationId));
});
asArray(props.charts)
  .filter(c => c.displayMode && c.displayMode !== "BASE")
  .forEach(c => {
    if (c.relationId)  skipKeys.add(String(c.relationId));
    if (c.subchartKey) skipKeys.add(String(c.subchartKey));
  });
const isBaseBar = (b) => {
  if (skipKeys.size === 0) return true;
  const s = String(b.key) + "|" + JSON.stringify(b.address ?? "");
  for (const k of skipKeys) if (s.includes(k)) return false;
  return true;
};

// 1) Read bar geometry BEFORE changing anything (base chart only)
const raw = [];
this.bars.forEach(b => {
  if (b.semanticType !== "DATA_BAR" || !isBaseBar(b)) return;
  const m = /catIndex(\d+):serIndex:(\d+)/.exec(b.key);
  if (!m) return;
  raw.push({
    bar: b, cat: +m[1], ser: +m[2],
    group: b.key.replace(/serIndex:\d+/, ""),        // one group per category and subchart
    x: b.getAbsoluteXPosition(), y: b.getAbsoluteYPosition(),
    w: b.getAbsoluteWidth(),     h: b.getAbsoluteHeight(),
  });
});

// 2) Direction: columns share the bottom edge, bars share the left edge
const same = arr => arr.every(v => Math.abs(v - arr[0]) < 1.5);
let columns;
if (override === "column") columns = true;
else if (override === "bar") columns = false;
else {
  const bottomsSame = same(raw.map(p => p.y + p.h));
  const leftsSame   = same(raw.map(p => p.x));
  if (bottomsSame && !leftsSame) columns = true;
  else if (leftsSame && !bottomsSame) columns = false;
  else columns = props.orientation === "HORIZONTAL";
}

const parsed = raw.map(p => {
  const pos  = columns ? p.x : p.y;
  const size = columns ? p.w : p.h;
  return { ...p, pos, size, center: pos + size / 2 };
});
const byAddr = new Map();
parsed.forEach(p => byAddr.set(JSON.stringify(p.bar.address), p));

// 3) Per category: keep bar width (or barWidth), offset from overlap,
//    keep the group centred on the original category centre
const groups = new Map();
parsed.forEach(p => {
  if (!groups.has(p.group)) groups.set(p.group, []);
  groups.get(p.group).push(p);
});
groups.forEach(items => {
  items.sort((a, b) => a.center - b.center || a.ser - b.ser);   // keep ORIGINAL visual order
  if (reverse) items.reverse();

  const n        = items.length;
  const origSize = Math.max(...items.map(p => p.size));
  const spanMid  = (Math.min(...items.map(p => p.pos)) + Math.max(...items.map(p => p.pos + p.size))) / 2;
  const newSize  = Math.max(1, Number.isFinite(widthPx) ? widthPx : origSize * widthPct);
  const step     = newSize * (1 - overlap);
  const start    = spanMid - (newSize + (n - 1) * step) / 2;

  items.forEach((p, i) => {
    const target = start + i * step;
    p.delta = target - p.pos;
    p.newCenter = target + newSize / 2;
    p.bar.addStyles({
      name: "xfl-bar-overlap",
      styles: columns ? `width: ${newSize}px; transform: translateX(${p.delta}px);`
                      : `height: ${newSize}px; transform: translateY(${p.delta}px);`,
    });
  });
});

// 4) Re-anchor value labels on their own bar
const fs = parseFloat(String(props.fontSize)) || 12;
const textWidth = t => {
  try {
    const ctx = new OffscreenCanvas(1, 1).getContext("2d");
    ctx.font = `${fs}px sans-serif`;
    return ctx.measureText(t).width;
  } catch (e) { return String(t).length * fs * 0.56; }
};

const placed = [];
let unmatched = 0;
this.labels.filter(l => l.semanticType === "VALUE_LABEL_BAR").forEach(l => {
  const p = byAddr.get(JSON.stringify(l.address));
  if (!p) { unmatched++; return; }                      // e.g. labels of deviation charts

  const lx = l.getAbsoluteXPosition(), ly = l.getAbsoluteYPosition();
  const lw = l.getAbsoluteWidth()  || textWidth(l.text);
  const lh = l.getAbsoluteHeight() || fs * 1.2;
  const v   = (p.bar.y?.scaledValue?.dataPoint ?? p.bar.x?.scaledValue?.dataPoint)?.value;
  const neg = typeof v === "number" && v < 0;
  const gap = perSer("labelGap", p.ser, 3);

  let tx, ty;
  if (columns) { tx = p.newCenter - lw / 2; ty = neg ? p.y + p.h + gap : p.y - gap - lh; }
  else         { ty = p.newCenter - lh / 2; tx = neg ? p.x - gap - lw : p.x + p.w + gap; }
  placed.push({ l, p, lx, ly, lw, lh, tx, ty,
                dxS: perSer("labelDx", p.ser, 0), dyS: perSer("labelDy", p.ser, 0) });
});

// Resolve collisions within a category: push labels towards their own bar's side
const byGroup = new Map();
placed.forEach(q => {
  if (!byGroup.has(q.p.group)) byGroup.set(q.p.group, []);
  byGroup.get(q.p.group).push(q);
});
byGroup.forEach(list => {
  list.sort((a, b) => columns ? a.tx - b.tx : a.ty - b.ty);
  for (let i = 1; i < list.length; i++) {
    const a = list[i - 1], b = list[i];
    if (columns) {
      const ov = a.tx + a.lw + 2 - b.tx;
      if (ov > 0 && a.ty < b.ty + b.lh && b.ty < a.ty + a.lh) { a.tx -= ov / 2; b.tx += ov / 2; }
    } else {
      const ov = a.ty + a.lh + 1 - b.ty;
      if (ov > 0 && a.tx < b.tx + b.lw && b.tx < a.tx + a.lw) { a.ty -= ov / 2; b.ty += ov / 2; }
    }
  }
});

// Apply – manual per-series offset AFTER collision resolution so it is never swallowed
placed.forEach((q, i) => {
  const dx = q.tx + q.dxS - q.lx, dy = q.ty + q.dyS - q.ly;
  q.l.addStyles({ name: "xfl-label-place", styles: `transform: translate(${dx}px, ${dy}px);` });
  if (debug && i < 6) console.log("LABEL", q.l.text, "ser", q.p.ser, "translate", dx.toFixed(1), dy.toFixed(1));
});

if (debug) console.log("skipKeys", [...skipKeys]);
console.log(`XFL bar overlap: ${Math.round(overlap * 100)} %, ${columns ? "columns" : "bars"}, ${parsed.length} bars, labels placed: ${placed.length}, unmatched: ${unmatched}`);
```

```json
[{ "key": "barOverlap", "value": "50" },
 { "key": "barWidth",   "value": "100" },
 { "key": "labelDy1",   "value": "0" },
 { "key": "debug",      "value": "false" }]
```

Notes:
- Low overlap at full width makes the group wider than before — it can reach into the neighbouring
  category. Reduce `barWidth` (e.g. `60`) in that case.
- If deviation bars are still moved, `getProperties()` probably exposes the config under other names:
  set `debug = true`, check the logged `skipKeys`, and add the missing key via the `skipKeys` variable.
- The per-series index `n` in `labelDx<n>` is the `serIndex` from the bar key; `debug` prints it per label.

---

## Common mistakes to avoid

**1. Missing null checks on `dataPoint`**
Not every `ViewItem` has a `dataPoint`. Always check before accessing `.value`:
```javascript
const value = bar.dataPoint?.cellRepresentingDataPoint?.value;
if (value === undefined) return;
```

**2. Mixing up `rowIndex` and `columnIndex`**
Bars from different series share the same `semanticType`. For `DATA_BAR` it was observed that
`rowIndex` is the **category** and `columnIndex` the **series** — using `rowIndex` as series index
shaded along the categories instead of the series. The most robust source is the bar key:
```javascript
const m = /catIndex(\d+):serIndex:(\d+)/.exec(bar.key);
const cat = +m[1], ser = +m[2];
```
If in doubt, log `bar.key`, `bar.rowIndex`, `bar.columnIndex` for a few bars before relying on either.

**3. Highlight manipulation without a highlights config entry**
HIGHLIGHT_* viewItems only exist if a `highlights` config entry is present in
`visual.json`. A placeholder entry with any two addresses is sufficient — the XFL
script overrides positions at runtime.

**4. `styles` and `rowIndex` on PIN_HEAD**
`PIN_HEAD` (the circle marker in a pin chart) ignores `styles` and `outlined` completely.
Only `color` has an effect. In addition, `rowIndex` is not set — always identify the
series via `address`:
```javascript
this.viewModel.forEach(item => {
  if (item.semanticType !== "PIN_HEAD") return;
  const version = item.address ? Object.values(item.address).join("|") : "";
  if (version.includes("FC")) item.color = "white"; // simulates a hollow marker
});
```

**5. `getXflVariable` returns string**
All variable values are strings. Always convert explicitly:
```javascript
const n = Number(this.getXflVariable("myNumber"));
const b = this.getXflVariable("myFlag") === "true";
```
Avoid `Number(v) || default` when `0` is a valid value (e.g. 0 % overlap) — it silently becomes the
default. Use `Number.isFinite(parseFloat(v)) ? … : default`, and tolerate `"50%"` and `"0,5"`.

**6. Coloring bars via `styles`**
`bar.styles` / `addStyles` with `fill` had no visible effect on `DATA_BAR` in practice;
`bar.color = "#hex"` worked immediately. Use `styles`/`addStyles` for geometry (`width`, `transform`)
and labels, `color` for the bar fill.

**7. Forgetting that `this.bars` includes deviation charts**
Every subchart's bars are in `this.bars`. Scripts meant for the base chart must exclude deviation
bars explicitly (see Patterns 10 and 11), otherwise IBCS deviation colors or positions get overwritten.

**8. Changing geometry before reading it**
When moving or resizing bars, read all `getAbsolute*()` values first, then apply styles. Order the
bars of a category by their original visual position, not by `serIndex`, or bars swap sides.
