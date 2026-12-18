---
title: "ta"
---

<script setup>
import { ref } from 'vue'
const _s0 = ref(0)
const _s1 = ref(0)
const _s2 = ref(0)
const _s3 = ref(0)
const _s4 = ref(0)
const _s5 = ref(0)
const _s6 = ref(0)
const _s7 = ref(0)
</script>

# ta

## Types

| Name | Description |
| --- | --- |
| [`PivotType`](/api/stdlib/ta/PivotType) | Pivot point calculation method for <a class="stdlib-ref" data-key="ta::pivot_point_levels" href="/api/stdlib/ta/#pivot_point_levels">ta.pivot_point_levels</a>. |

## Properties

### accdist {#accdist}

**Type:** <code>series&nbsp;float</code>

Accumulation/Distribution Line (ADL).

It measures the cumulative flow of money into and out of a security.

---

### iii {#iii}

**Type:** <code>series&nbsp;float</code>

Intraday Intensity Index (III).

It measures the flow of volume into and out of a security.

---

### nvi {#nvi}

**Type:** <code>series&nbsp;float</code>

Negative Volume Index (NVI).

It focuses on days when the volume decreases compared to the previous day.

---

### obv {#obv}

**Type:** <code>const&nbsp;float</code>

On-Balance Volume (OBV).

It measures buying and selling pressure as a cumulative indicator that adds volume on up days and subtracts volume on down days.

---

### pvi {#pvi}

**Type:** <code>const&nbsp;float</code>

Positive Volume Index (PVI).

It focuses on days when the volume increases compared to the previous day.

---

### pvt {#pvt}

**Type:** <code>const&nbsp;float</code>

Price Volume Trend (PVT).

It combines price and volume to determine the strength of price movements.

---

### tr {#prop-tr}

**Type:** <code>series&nbsp;float</code>

True Range (TR) with na handling enabled.

Equivalent to `ta.tr(handle_na = true)`.

---

### vwap {#prop-vwap}

**Type:** <code>series&nbsp;float</code>

Daily Volume Weighted Average Price using hlc3 as source.

Resets at the start of each day. This is the standard VWAP used on most trading platforms.

---

### wad {#wad}

**Type:** <code>const&nbsp;float</code>

Williams Accumulation/Distribution (WAD).

It measures buying and selling pressure by comparing the close price to the high-low range.

---

### wvad {#wvad}

**Type:** <code>const&nbsp;float</code>

Williams Variable Accumulation/Distribution (WVAAD).

It adjusts the accumulation/distribution calculation by considering the position of the close price within the true range.

## Functions

### alma {#alma}

```navi
alma(
    series: series float,
    length: series int,
    offset: simple float,
    sigma: simple float,
    floor: simple bool = false
  ): series float
```

Arnaud Legoux Moving Average.

It uses Gaussian distribution as weights for moving average.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | <code>series&nbsp;float</code> |  | Series of values to process. |
| `length` | <code>series&nbsp;int</code> |  | Number of bars (length). |
| `offset` | <code>simple&nbsp;float</code> |  | Controls tradeoff between smoothness (closer to 1) and responsiveness (closer to 0). |
| `sigma` | <code>simple&nbsp;float</code> |  | Changes the smoothness of ALMA. The larger sigma the smoother ALMA. |
| `floor` | <code>simple&nbsp;bool</code> | `false` | Specifies whether the offset calculation is floored before ALMA is calculated. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>

---

### atr {#atr}

```navi
atr(length: simple int): series float
```

Calculates the Average True Range (ATR) of a financial instrument over a specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the ATR calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::rma" href="/api/stdlib/ta/#rma">ta.rma</a>, <a class="stdlib-ref" data-key="ta::supertrend" href="/api/stdlib/ta/#supertrend">ta.supertrend</a>

---

### bars_since {#bars_since}

```navi
bars_since(condition: series bool): series int
```

Counts the number of bars since the last time the condition was true.

If the condition has never been true, it returns na.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `condition` | <code>series&nbsp;bool</code> |  | The boolean condition to check. |

**Returns:** <code>series&nbsp;int</code> — The number of bars since the condition was last true, or `na` if it has never been true.

**See Also:** <a class="stdlib-ref" data-key="ta::highest_bars" href="/api/stdlib/ta/#highest_bars">ta.highest_bars</a>, <a class="stdlib-ref" data-key="ta::lowest_bars" href="/api/stdlib/ta/#lowest_bars">ta.lowest_bars</a>

---

### bb {#bb}

```navi
bb(series: series float, length: series int, mult: simple float)
```

Bollinger Bands (BB).

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | <code>series&nbsp;float</code> |  | The input series for BB calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |
| `mult` | <code>simple&nbsp;float</code> |  | The multiplier for the standard deviation bands. |

**Returns:** A tuple of `[basis, upper, lower]` where basis is the SMA, upper/lower are basis ± mult × stdev.

**Examples**

```navi
let (bbBasis, bbUpper, bbLower) = ta.bb(close, 20, 2.0);
plot(bbBasis, title: "BB Basis", color: Color.ORANGE);
plot(bbUpper, title: "BB Upper", color: Color.BLUE);
plot(bbLower, title: "BB Lower", color: Color.BLUE);
```

**See Also:** <a class="stdlib-ref" data-key="ta::bbw" href="/api/stdlib/ta/#bbw">ta.bbw</a>, <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::stdev" href="/api/stdlib/ta/#stdev">ta.stdev</a>

---

### bbw {#bbw}

```navi
bbw(source: series float, length: series int, mult: simple float): series float
```

Bollinger Band Width (BBW).

It measures the width of the Bollinger Bands relative to the moving average.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for BBW calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |
| `mult` | <code>simple&nbsp;float</code> |  | The multiplier for the standard deviation bands. |

**Returns:** <code>series&nbsp;float</code> — The bandwidth as a percentage: `(upper - lower) / basis × 100`.

**See Also:** <a class="stdlib-ref" data-key="ta::bb" href="/api/stdlib/ta/#bb">ta.bb</a>, <a class="stdlib-ref" data-key="ta::stdev" href="/api/stdlib/ta/#stdev">ta.stdev</a>

---

### cci {#cci}

```navi
cci(source: series float, length: series int): series float
```

Commodity Channel Index (CCI).

It measures the deviation of the `series` series from its statistical mean.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::dev" href="/api/stdlib/ta/#dev">ta.dev</a>

---

### change {#change}

<OverloadTabs v-model="_s0" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">change</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> =</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> 1</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">change</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> =</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> 1</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">change</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> bool</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> =</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> 1</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> bool</span>"]' />

<div v-show="_s0 === 0">

Calculates the difference between the current `source` value and its value `length` bars ago.

Useful for measuring momentum or rate of change.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;int</code> |  | The integer series to compare. |
| `length` | <code>series&nbsp;int</code> | `1` | Number of bars to look back. Defaults to 1 (previous bar). |

**Returns:** <code>series&nbsp;int</code> — `source - source[length]`.

</div>

<div v-show="_s0 === 1">

Calculates the difference between the current `source` value and its value `length` bars ago.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The float series to compare. |
| `length` | <code>series&nbsp;int</code> | `1` | Number of bars to look back. Defaults to 1 (previous bar). |

**Returns:** <code>series&nbsp;float</code> — `source - source[length]`.

</div>

<div v-show="_s0 === 2">

Detects if a boolean value has changed from its value `length` bars ago.

Useful for detecting state transitions (e.g., signal flips).

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;bool</code> |  | The boolean series to compare. |
| `length` | <code>series&nbsp;int</code> | `1` | Number of bars to look back. Defaults to 1 (previous bar). |

**Returns:** <code>series&nbsp;bool</code> — `true` if the current value differs from the historical value, `false` otherwise.

</div>

---

### chop {#chop}

```navi
chop(length: simple int): series float
```

Choppiness Index (CHOP).

Quantifies how directional (trending) or sideways (choppy) the market is. Values near 100 signal maximum choppiness; values near the lower bound (≈ `100/log10(length)`) signal strong trend. Formula: `100 * log10(sum(ATR(1), length) / (highest_high - lowest_low)) / log10(length)`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>simple&nbsp;int</code> |  | The lookback period (must be &gt;= 2). |

**Returns:** <code>series&nbsp;float</code>

---

### cmf {#cmf}

```navi
cmf(length: simple int): series float
```

Chaikin Money Flow (CMF).

Measures buying and selling pressure over `length` bars using the Money Flow Multiplier weighted by volume. Positive values indicate accumulation; negative values indicate distribution. Formula: `sum(MFV, length) / sum(volume, length)` where `MFV = ((close - low) - (high - close)) / (high - low) * volume`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars to accumulate. |

**Returns:** <code>series&nbsp;float</code>

---

### cmo {#cmo}

```navi
cmo(series: series float, length: series int): series float
```

Chande Momentum Oscillator (CMO).

It measures the momentum of the `series` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between -100 and 100. Positive values indicate upward momentum, negative indicate downward.

**See Also:** <a class="stdlib-ref" data-key="ta::change" href="/api/stdlib/ta/#change">ta.change</a>

---

### cog {#cog}

```navi
cog(source: series float, length: series int): series float
```

Center of Gravity (COG).

It identifies the center of gravity of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

---

### correlation {#correlation}

```navi
correlation(
    source1: series float,
    source2: series float,
    length: series int
  ): series float
```

Pearson Correlation Coefficient between two series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source1` | <code>series&nbsp;float</code> |  | The first input series. |
| `source2` | <code>series&nbsp;float</code> |  | The second input series. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between -1.0 (perfectly negatively correlated) and 1.0 (perfectly positively correlated). 0.0 indicates no linear correlation.

---

### cross {#cross}

```navi
cross(source1: series float, source2: series float): series bool
```

Detects if `source1` has crossed `source2` in either direction.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source1` | <code>series&nbsp;float</code> |  | The first series to compare. |
| `source2` | <code>series&nbsp;float</code> |  | The second series to compare. |

**Returns:** <code>series&nbsp;bool</code>

**See Also:** <a class="stdlib-ref" data-key="ta::cross_over" href="/api/stdlib/ta/#cross_over">ta.cross_over</a>, <a class="stdlib-ref" data-key="ta::cross_under" href="/api/stdlib/ta/#cross_under">ta.cross_under</a>

---

### cross_over {#cross_over}

```navi
cross_over(source1: series float, source2: series float): series bool
```

Detects if `source1` has crossed over `source2`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source1` | <code>series&nbsp;float</code> |  | The first series to compare. |
| `source2` | <code>series&nbsp;float</code> |  | The second series to compare. |

**Returns:** <code>series&nbsp;bool</code>

**Examples**

```navi
let fastEma = ta.ema(close, 9);
let slowEma = ta.ema(close, 21);
if ta.cross_over(fastEma, slowEma) {
label.new(bar_index, low, "Buy", style: LabelStyle.Up);
}
```

**See Also:** <a class="stdlib-ref" data-key="ta::cross_under" href="/api/stdlib/ta/#cross_under">ta.cross_under</a>, <a class="stdlib-ref" data-key="ta::cross" href="/api/stdlib/ta/#cross">ta.cross</a>

---

### cross_under {#cross_under}

```navi
cross_under(source1: series float, source2: series float): series bool
```

Detects if `source1` has crossed under `source2`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source1` | <code>series&nbsp;float</code> |  | The first series to compare. |
| `source2` | <code>series&nbsp;float</code> |  | The second series to compare. |

**Returns:** <code>series&nbsp;bool</code>

**Examples**

```navi
let fastEma = ta.ema(close, 9);
let slowEma = ta.ema(close, 21);
if ta.cross_under(fastEma, slowEma) {
label.new(bar_index, high, "Sell", style: LabelStyle.Down);
}
```

**See Also:** <a class="stdlib-ref" data-key="ta::cross_over" href="/api/stdlib/ta/#cross_over">ta.cross_over</a>, <a class="stdlib-ref" data-key="ta::cross" href="/api/stdlib/ta/#cross">ta.cross</a>

---

### cum {#cum}

```navi
cum(source: series float): series float
```

Cumulative sum of the `source` series.

In other words it's a sum of all elements of the `source` series.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to accumulate. |

**Returns:** <code>series&nbsp;float</code>

---

### dema {#dema}

```navi
dema(source: series float, length: simple int): series float
```

Double Exponential Moving Average (DEMA).

Reduces the lag of a standard EMA by subtracting an EMA of the EMA. Formula: `2 * EMA(source, length) - EMA(EMA(source, length), length)`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The series to smooth. |
| `length` | <code>simple&nbsp;int</code> |  | The smoothing period. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>, <a class="stdlib-ref" data-key="ta::tema" href="/api/stdlib/ta/#tema">ta.tema</a>

---

### dev {#dev}

```navi
dev(source: series float, length: series int): series float
```

Mean Deviation of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

---

### dma {#dma}

```navi
dma(
    source: series float,
    fast_length: simple int,
    slow_length: simple int,
    smooth_length: simple int
  )
```

Different of Moving Average (DMA), also known as the parallel line difference indicator.

Measures the spread between a fast and a slow simple moving average, then smooths that spread with another simple moving average. The two lines are read like MACD: a `dif` crossing above `ama` is bullish, below is bearish. Formula: `dif = SMA(source, fast_length) - SMA(source, slow_length)`, `ama = SMA(dif, smooth_length)`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `fast_length` | <code>simple&nbsp;int</code> |  | The length for the fast SMA. |
| `slow_length` | <code>simple&nbsp;int</code> |  | The length for the slow SMA. |
| `smooth_length` | <code>simple&nbsp;int</code> |  | The length of the SMA applied to `dif`. |

**Returns:** A tuple of `[dif, ama]` where ama = SMA(dif, smooth_length).

**Examples**

```navi
let (dif, ama) = ta.dma(close, 10, 50, 10);
plot(dif, title: "DIF", color: Color.BLUE);
plot(ama, title: "AMA", color: Color.ORANGE);
```

**See Also:** <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::macd" href="/api/stdlib/ta/#macd">ta.macd</a>

---

### dmi {#dmi}

```navi
dmi(di_length: simple int, adx_smoothing: simple int)
```

Directional Movement Index (DMI).

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `di_length` | <code>simple&nbsp;int</code> |  | The length for Directional Indicator calculation. |
| `adx_smoothing` | <code>simple&nbsp;int</code> |  | The smoothing length for ADX calculation. |

**Returns:** A tuple of `[plus_di, minus_di, adx]`, all expressed as percentages (0–100).

**See Also:** <a class="stdlib-ref" data-key="ta::atr" href="/api/stdlib/ta/#atr">ta.atr</a>, <a class="stdlib-ref" data-key="ta::rma" href="/api/stdlib/ta/#rma">ta.rma</a>

---

### ema {#ema}

```navi
ema(source: series float, length: simple int): series float
```

Exponential Moving Average (EMA).

It gives more weight to recent prices to make it more responsive to new information.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**Examples**

```navi
let ema12 = ta.ema(close, 12);
let ema26 = ta.ema(close, 26);
plot(ema12, title: "EMA 12", color: Color.GREEN);
plot(ema26, title: "EMA 26", color: Color.RED);
```

**See Also:** <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::wma" href="/api/stdlib/ta/#wma">ta.wma</a>, <a class="stdlib-ref" data-key="ta::rma" href="/api/stdlib/ta/#rma">ta.rma</a>, <a class="stdlib-ref" data-key="ta::dema" href="/api/stdlib/ta/#dema">ta.dema</a>, <a class="stdlib-ref" data-key="ta::tema" href="/api/stdlib/ta/#tema">ta.tema</a>

---

### falling {#falling}

```navi
falling(source: series float, length: series int): series bool
```

Checks if the `source` series is falling over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to check. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;bool</code>

**See Also:** <a class="stdlib-ref" data-key="ta::rising" href="/api/stdlib/ta/#rising">ta.rising</a>

---

### highest {#highest}

<OverloadTabs v-model="_s1" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">highest</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">highest</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>"]' />

<div v-show="_s1 === 0">

Returns the highest value of the `high` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;float</code>

</div>

<div v-show="_s1 === 1">

Returns the highest value of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;float</code>

**Examples**

```navi
let highestHigh = ta.highest(high, 20);
plot(highestHigh, title: "20-bar High", color: Color.RED,
style: PlotStyle.Stepline);
```

</div>

---

### highest_bars {#highest_bars}

<OverloadTabs v-model="_s2" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">highest_bars</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">highest_bars</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span>"]' />

<div v-show="_s2 === 0">

Returns the number of bars since the highest value of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;int</code> — A non-positive offset (0 if the highest is the current bar, negative otherwise), or `na` if any value in the window is `na`.

</div>

<div v-show="_s2 === 1">

Returns the number of bars since the highest value of the `high` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;int</code>

</div>

---

### hma {#hma}

```navi
hma(source: series float, length: simple int): series float
```

Hull Moving Average (HMA).

It aims to reduce lag while maintaining a smooth curve.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>, <a class="stdlib-ref" data-key="ta::wma" href="/api/stdlib/ta/#wma">ta.wma</a>

---

### kc {#kc}

```navi
kc(
    series: series float,
    length: simple int,
    mult: simple float,
    use_true_range: simple bool = true
  )
```

Keltner Channels (KC).

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | <code>series&nbsp;float</code> |  | The input series for KC calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the calculation. |
| `mult` | <code>simple&nbsp;float</code> |  | The multiplier for the channel bands. |
| `use_true_range` | <code>simple&nbsp;bool</code> | `true` | Whether to use True Range. |

**Returns:** A tuple of `[basis, upper, lower]` where basis is the EMA, upper/lower are basis ± mult × range EMA.

**See Also:** <a class="stdlib-ref" data-key="ta::kcw" href="/api/stdlib/ta/#kcw">ta.kcw</a>, <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>, <a class="stdlib-ref" data-key="ta::atr" href="/api/stdlib/ta/#atr">ta.atr</a>

---

### kcw {#kcw}

```navi
kcw(
    series: series float,
    length: simple int,
    mult: simple float,
    use_true_range: simple bool = true
  ): series float
```

Keltner Channel Width (KCW).

It measures the width of the Keltner Channels relative to the moving average.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | <code>series&nbsp;float</code> |  | The input series for KCW calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the calculation. |
| `mult` | <code>simple&nbsp;float</code> |  | The multiplier for the channel bands. |
| `use_true_range` | <code>simple&nbsp;bool</code> | `true` | Whether to use True Range. |

**Returns:** <code>series&nbsp;float</code> — The channel width as a ratio: `(upper - lower) / basis`.

**See Also:** <a class="stdlib-ref" data-key="ta::kc" href="/api/stdlib/ta/#kc">ta.kc</a>

---

### linreg {#linreg}

```navi
linreg(
    source: series float,
    length: series int,
    offset: simple int
  ): series float
```

Linear Regression (LINREG).

It fits a linear regression line to the `source` series over the specified `length` and returns the value at the given `offset`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the regression. |
| `offset` | <code>simple&nbsp;int</code> |  | The offset for the regression line (future bar offset). |

**Returns:** <code>series&nbsp;float</code>

---

### lowest {#lowest}

<OverloadTabs v-model="_s3" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">lowest</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">lowest</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>"]' />

<div v-show="_s3 === 0">

Returns the lowest value of the `low` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;float</code>

</div>

<div v-show="_s3 === 1">

Returns the lowest value of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;float</code>

</div>

---

### lowest_bars {#lowest_bars}

<OverloadTabs v-model="_s4" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">lowest_bars</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">lowest_bars</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(length</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span>"]' />

<div v-show="_s4 === 0">

Returns the number of bars since the lowest value of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;int</code> — A non-positive offset (0 if the lowest is the current bar, negative otherwise), or `na` if any value in the window is `na`.

</div>

<div v-show="_s4 === 1">

Returns the number of bars since the lowest value of the `low` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;int</code>

</div>

---

### macd {#macd}

```navi
macd(
    source: series float,
    fast_length: simple int,
    slow_length: simple int,
    signal_length: simple int
  )
```

Moving Average Convergence Divergence (MACD).

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `fast_length` | <code>simple&nbsp;int</code> |  | The length for the fast EMA. |
| `slow_length` | <code>simple&nbsp;int</code> |  | The length for the slow EMA. |
| `signal_length` | <code>simple&nbsp;int</code> |  | The length for the signal line EMA. |

**Returns:** A tuple of `[macd_line, signal_line, histogram]` where histogram = macd_line − signal_line.

**Examples**

```navi
let (macdLine, signalLine, histLine) = ta.macd(close, 12, 26, 9);
plot(macdLine,   title: "MACD",     color: Color.BLUE);
plot(signalLine, title: "Signal",   color: Color.ORANGE);
plot(histLine, title: "Hist", color: Color.GRAY, style: PlotStyle.Histogram);
```

**See Also:** <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>

---

### max {#max}

```navi
max(source: series float): series float
```

Returns the maximum value of the `source` series.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |

**Returns:** <code>series&nbsp;float</code>

---

### median {#median}

```navi
median(source: series float, length: series int): series float
```

Returns the median value of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::mode" href="/api/stdlib/ta/#mode">ta.mode</a>

---

### mfi {#mfi}

```navi
mfi(series: series float, length: series int): series float
```

Money Flow Index (MFI).

It measures the inflow and outflow of money into an asset over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between 0 and 100. Values above 80 indicate overbought conditions, below 20 indicate oversold.

---

### min {#min}

```navi
min(source: series float): series float
```

Returns the minimum value of the `source` series.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |

**Returns:** <code>series&nbsp;float</code>

---

### mode {#mode}

```navi
mode(source: series float, length: series int): series float
```

Returns the mode (most frequently occurring value) of the `series` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::median" href="/api/stdlib/ta/#median">ta.median</a>

---

### mom {#mom}

```navi
mom(source: series float, length: series int): series float
```

Calculates the momentum of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::change" href="/api/stdlib/ta/#change">ta.change</a>, <a class="stdlib-ref" data-key="ta::roc" href="/api/stdlib/ta/#roc">ta.roc</a>

---

### percent_rank {#percent_rank}

```navi
percent_rank(source: series float, length: series int): series float
```

Returns the percentile rank of the current value in the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between 0 and 100 indicating the percentage of values that are less than or equal to the current value.

---

### percentile_linear_interpolation {#percentile_linear_interpolation}

```navi
percentile_linear_interpolation(
    source: series float,
    length: series int,
    percentage: simple float
  ): series float
```

Returns the percentile value of the `source` series over the specified `length` using linear interpolation.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |
| `percentage` | <code>simple&nbsp;float</code> |  | The percentile value (0-100). |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::percentile_nearest_rank" href="/api/stdlib/ta/#percentile_nearest_rank">ta.percentile_nearest_rank</a>

---

### percentile_nearest_rank {#percentile_nearest_rank}

```navi
percentile_nearest_rank(
    source: series float,
    length: series int,
    percentage: simple float
  ): series float
```

Returns the percentile value of the `source` series over the specified `length` using the nearest-rank method.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |
| `percentage` | <code>simple&nbsp;float</code> |  | The percentile value (0-100). |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::percentile_linear_interpolation" href="/api/stdlib/ta/#percentile_linear_interpolation">ta.percentile_linear_interpolation</a>

---

### pivot_high {#pivot_high}

<OverloadTabs v-model="_s5" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">pivot_high</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, left_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, right_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">pivot_high</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(left_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, right_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>"]' />

<div v-show="_s5 === 0">

Returns the price of the pivot high point.

It returns 'NaN', if there was no pivot high point.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to analyze. |
| `left_bars` | <code>series&nbsp;int</code> |  | The number of bars to the left to check. |
| `right_bars` | <code>series&nbsp;int</code> |  | The number of bars to the right to check. |

**Returns:** <code>series&nbsp;float</code> — The pivot high price (offset by `right_bars`), or `na` if no pivot is found at that point.

</div>

<div v-show="_s5 === 1">

Returns the price of the pivot high point.

It returns 'NaN', if there was no pivot high point.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `left_bars` | <code>series&nbsp;int</code> |  | The number of bars to the left to check. |
| `right_bars` | <code>series&nbsp;int</code> |  | The number of bars to the right to check. |

**Returns:** <code>series&nbsp;float</code> — The pivot high price (offset by `right_bars`), or `na` if no pivot is found at that point.

</div>

---

### pivot_low {#pivot_low}

<OverloadTabs v-model="_s6" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">pivot_low</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, left_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, right_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">pivot_low</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(left_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, right_bars</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> int</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>"]' />

<div v-show="_s6 === 0">

Returns the price of the pivot low point.

It returns 'NaN', if there was no pivot low point.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to analyze. |
| `left_bars` | <code>series&nbsp;int</code> |  | The number of bars to the left to check. |
| `right_bars` | <code>series&nbsp;int</code> |  | The number of bars to the right to check. |

**Returns:** <code>series&nbsp;float</code> — The pivot low price (offset by `right_bars`), or `na` if no pivot is found at that point.

</div>

<div v-show="_s6 === 1">

Returns the price of the pivot low point.

It returns 'NaN', if there was no pivot low point.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `left_bars` | <code>series&nbsp;int</code> |  | The number of bars to the left to check. |
| `right_bars` | <code>series&nbsp;int</code> |  | The number of bars to the right to check. |

**Returns:** <code>series&nbsp;float</code> — The pivot low price (offset by `right_bars`), or `na` if no pivot is found at that point.

</div>

---

### pivot_point_levels {#pivot_point_levels}

```navi
pivot_point_levels(
    type: series PivotType,
    change: series bool
  ): series Array<float>
```

Returns an array of pivot point levels for the specified pivot type.

The returned array contains up to 11 values in the order: [P, S1, R1, S2, R2, S3, R3, S4, R4, S5, R5]. Levels that do not apply for the chosen type are `na`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | <code>series&nbsp;<a class="stdlib-ref" href="/api/stdlib/ta/PivotType">PivotType</a></code> |  | The pivot calculation method. |
| `change` | <code>series&nbsp;bool</code> |  | `true` on the first bar of a new pivot period. |

**Returns:** <code>series&nbsp;<a class="stdlib-ref" href="/api/stdlib/prelude/Array">Array</a>&lt;float&gt;</code>

---

### range {#range}

```navi
range(source: series float, length: series int): series float
```

Returns the range (difference between highest and lowest) of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to evaluate. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

---

### rci {#rci}

```navi
rci(source: series float, length: simple int): series float
```

Rank Correlation Index (RCI).

It measures the strength and direction of a linear relationship between the ranks of two variables over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between -100 and 100. +100 means prices are perfectly rising, -100 means perfectly falling.

---

### rising {#rising}

```navi
rising(source: series float, length: series int): series bool
```

Checks if the `source` series is rising over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series to check. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars to check. |

**Returns:** <code>series&nbsp;bool</code>

**See Also:** <a class="stdlib-ref" data-key="ta::falling" href="/api/stdlib/ta/#falling">ta.falling</a>

---

### rma {#rma}

```navi
rma(source: series float, length: simple int): series float
```

Recursive Moving Average (RMA).

It is similar to an Exponential Moving Average (EMA) but uses a different smoothing factor.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The length for the RMA calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>

---

### roc {#roc}

```navi
roc(source: series float, length: series int): series float
```

Rate of Change (ROC).

It measures the percentage change between the current value and the value `length` bars ago.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the comparison. |

**Returns:** <code>series&nbsp;float</code> — The percentage change: `100 × (source − source[length]) / source[length]`.

**See Also:** <a class="stdlib-ref" data-key="ta::change" href="/api/stdlib/ta/#change">ta.change</a>, <a class="stdlib-ref" data-key="ta::mom" href="/api/stdlib/ta/#mom">ta.mom</a>

---

### rsi {#rsi}

```navi
rsi(source: series float, length: simple int): series float
```

Relative Strength Index (RSI).

It measures the speed and change of price movements over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>simple&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between 0 and 100. Values above 70 typically indicate overbought, below 30 oversold.

**Examples**

```navi
let rsiValue = ta.rsi(close, 14);
plot(rsiValue, title: "RSI", color: Color.PURPLE);
hline(70, "Overbought", color: Color.RED);
hline(30, "Oversold", color: Color.GREEN);
```

**See Also:** <a class="stdlib-ref" data-key="ta::rma" href="/api/stdlib/ta/#rma">ta.rma</a>, <a class="stdlib-ref" data-key="ta::stoch" href="/api/stdlib/ta/#stoch">ta.stoch</a>

---

### sar {#sar}

```navi
sar(start: simple float, inc: simple float, max: simple float): series float
```

Parabolic SAR.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `start` | <code>simple&nbsp;float</code> |  | The starting acceleration factor. |
| `inc` | <code>simple&nbsp;float</code> |  | The increment for the acceleration factor. |
| `max` | <code>simple&nbsp;float</code> |  | The maximum acceleration factor. |

**Returns:** <code>series&nbsp;float</code> — The SAR value for the current bar.

---

### sma {#sma}

```navi
sma(source: series float, length: series int): series float
```

Simple Moving Average (SMA).

Calculates the average of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**Examples**

```navi
let sma20 = ta.sma(close, 20);
plot(sma20, title: "SMA 20", color: Color.BLUE);
```

**See Also:** <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>, <a class="stdlib-ref" data-key="ta::wma" href="/api/stdlib/ta/#wma">ta.wma</a>, <a class="stdlib-ref" data-key="ta::rma" href="/api/stdlib/ta/#rma">ta.rma</a>, <a class="stdlib-ref" data-key="ta::hma" href="/api/stdlib/ta/#hma">ta.hma</a>

---

### stdev {#stdev}

```navi
stdev(
    source: series float,
    length: series int,
    biased: series bool = true
  ): series float
```

Calculates the standard deviation of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |
| `biased` | <code>series&nbsp;bool</code> | `true` | If true, function will calculate using a biased estimate of the entire population, if false - unbiased estimate of a sample. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::variance" href="/api/stdlib/ta/#variance">ta.variance</a>, <a class="stdlib-ref" data-key="ta::bb" href="/api/stdlib/ta/#bb">ta.bb</a>

---

### stoch {#stoch}

```navi
stoch(
    source: series float,
    high: series float,
    low: series float,
    length: series int
  ): series float
```

Stochastic Oscillator (STOCH).

It compares the `source` series to its price range over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `high` | <code>series&nbsp;float</code> |  | The high series for the range. |
| `low` | <code>series&nbsp;float</code> |  | The low series for the range. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between 0 and 100 representing the position of the source within the high-low range.

**See Also:** <a class="stdlib-ref" data-key="ta::rsi" href="/api/stdlib/ta/#rsi">ta.rsi</a>, <a class="stdlib-ref" data-key="ta::wpr" href="/api/stdlib/ta/#wpr">ta.wpr</a>

---

### supertrend {#supertrend}

```navi
supertrend(factor: series float, atr_period: simple int)
```

SuperTrend indicator.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `factor` | <code>series&nbsp;float</code> |  | The multiplier for ATR in the SuperTrend calculation. |
| `atr_period` | <code>simple&nbsp;int</code> |  | The period for ATR calculation. |

**Returns:** A tuple of `[super_trend, direction]` where direction is -1 (uptrend/bullish) or 1 (downtrend/bearish).

**See Also:** <a class="stdlib-ref" data-key="ta::atr" href="/api/stdlib/ta/#atr">ta.atr</a>

---

### swma {#swma}

```navi
swma(source: series float): series float
```

Smoothed Weighted Moving Average (SWMA).

It applies weighted moving average smoothing to the `source` series.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |

**Returns:** <code>series&nbsp;float</code>

---

### tema {#tema}

```navi
tema(source: series float, length: simple int): series float
```

Triple Exponential Moving Average (TEMA).

Further reduces EMA lag using three layers of smoothing. Formula: `3*EMA1 - 3*EMA2 + EMA3` where each EMA is applied to the previous layer's output.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The series to smooth. |
| `length` | <code>simple&nbsp;int</code> |  | The smoothing period. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>, <a class="stdlib-ref" data-key="ta::dema" href="/api/stdlib/ta/#dema">ta.dema</a>

---

### tr {#fn-tr}

```navi
tr(handle_na: simple bool): series float
```

True Range (TR).

Measures volatility by accounting for gaps between bars. TR is the greatest of: (high - low), |high - previous close|, |low - previous close|. This captures overnight gaps and limit moves that high-low alone would miss.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `handle_na` | <code>simple&nbsp;bool</code> |  | If true and previous close is `na` (first bar), uses `high - low` as TR. If false, returns `na` in that case. |

**Returns:** <code>series&nbsp;float</code>

---

### tsi {#tsi}

```navi
tsi(
    source: series float,
    short_length: simple int,
    long_length: simple int
  ): series float
```

True Strength Index (TSI).

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `short_length` | <code>simple&nbsp;int</code> |  | The short EMA length for TSI calculation. |
| `long_length` | <code>simple&nbsp;int</code> |  | The long EMA length for TSI calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between -1.0 and 1.0 representing momentum strength and direction.

---

### value_when {#value_when}

```navi
value_when<T>(
    condition: series bool,
    source: series T,
    occurrence: simple int
  ): series T
```

Returns the value of the `source` series at the time when the `condition` was true for the specified `occurrence`.

The `occurrence` parameter selects which match to return: 0 for the most recent, 1 for the one before that, etc.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `condition` | <code>series&nbsp;bool</code> |  | The condition to evaluate. |
| `source` | <code>series&nbsp;T</code> |  | The series to retrieve the value from. |
| `occurrence` | <code>simple&nbsp;int</code> |  | Which occurrence to retrieve (0 for the most recent). |

**Returns:** <code>series&nbsp;T</code> — The `source` value at the specified occurrence, or `na` if fewer matches have occurred.

---

### variance {#variance}

```navi
variance(
    source: series float,
    length: series int,
    biased: series bool = true
  ): series float
```

Variance of the `source` series over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |
| `biased` | <code>series&nbsp;bool</code> | `true` | If true, uses biased estimation; if false, uses unbiased estimation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::stdev" href="/api/stdlib/ta/#stdev">ta.stdev</a>

---

### vhf {#vhf}

```navi
vhf(source: series float, length: simple int): series float
```

Vertical Horizontal Filter (VHF).

Identifies whether the market is trending or ranging by comparing the price range to the sum of absolute bar-to-bar changes. Higher values indicate a stronger trend; lower values indicate choppiness. Formula: `(highest - lowest) / sum(|change|, length)`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The price series to analyze. |
| `length` | <code>simple&nbsp;int</code> |  | The lookback period. |

**Returns:** <code>series&nbsp;float</code>

---

### vwap {#fn-vwap}

<OverloadTabs v-model="_s7" :labels='["<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">vwap</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, anchor</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> bool</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, stdev_mult</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">)</span>","<span style=\"color:#6F42C1;--shiki-dark:#B392F0\">vwap</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(source</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">, anchor</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> bool</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> =</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\"> timeframe.</span><span style=\"color:#6F42C1;--shiki-dark:#B392F0\">change</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">(</span><span style=\"color:#032F62;--shiki-dark:#9ECBFF\">\"1D\"</span><span style=\"color:#24292E;--shiki-dark:#E1E4E8\">))</span><span style=\"color:#D73A49;--shiki-dark:#F97583\">:</span><span style=\"color:#D73A49;--shiki-dark:#F97583\"> series</span><span style=\"color:#005CC5;--shiki-dark:#79B8FF\"> float</span>"]' />

<div v-show="_s7 === 0">

Volume Weighted Average Price with optional standard deviation bands.

VWAP accumulates since the anchor resets (typically daily) and weights price by volume, giving a benchmark that institutions often use. Returns a tuple of [vwap, upper_band, lower_band] where bands are vwap +/- stdev_mult * stddev.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The price series (commonly hlc3). |
| `anchor` | <code>series&nbsp;bool</code> |  | When true, resets the VWAP calculation. Typically `timeframe.change("1D")`. |
| `stdev_mult` | <code>series&nbsp;float</code> |  | Multiplier for standard deviation bands. Use `na` to disable bands. |

**Returns:** A tuple of `[vwap, upper_band, lower_band]`. Bands are `na` when `stdev_mult` is `na`.

</div>

<div v-show="_s7 === 1">

Volume Weighted Average Price without bands.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The price series (commonly hlc3). |
| `anchor` | <code>series&nbsp;bool</code> | `timeframe.change("1D")` | When true, resets the VWAP. Defaults to daily reset (`timeframe.change("1D")`). |

**Returns:** <code>series&nbsp;float</code> — A single VWAP series that resets when `anchor` is true.

</div>

---

### vwma {#vwma}

```navi
vwma(source: series float, length: series int): series float
```

Volume Weighted Moving Average (VWMA).

It gives more weight to periods with higher volume.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

---

### wma {#wma}

```navi
wma(source: series float, length: series int): series float
```

Weighted Moving Average (WMA).

It assigns more weight to recent data points.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | <code>series&nbsp;float</code> |  | The input series for the calculation. |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code>

**See Also:** <a class="stdlib-ref" data-key="ta::sma" href="/api/stdlib/ta/#sma">ta.sma</a>, <a class="stdlib-ref" data-key="ta::ema" href="/api/stdlib/ta/#ema">ta.ema</a>, <a class="stdlib-ref" data-key="ta::hma" href="/api/stdlib/ta/#hma">ta.hma</a>

---

### wpr {#wpr}

```navi
wpr(length: series int): series float
```

Williams Percent Range (WPR).

It measures overbought and oversold levels by comparing the `close` price to the high-low range over the specified `length`.

**Parameters**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `length` | <code>series&nbsp;int</code> |  | The number of bars for the calculation. |

**Returns:** <code>series&nbsp;float</code> — A value between -100 and 0. Values above -20 indicate overbought, below -80 indicate oversold.

**See Also:** <a class="stdlib-ref" data-key="ta::stoch" href="/api/stdlib/ta/#stoch">ta.stoch</a>
