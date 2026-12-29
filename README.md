# LW_MoneyFlow

## WMFI Proxy for TradingView

`wmfi_proxy.pine` is a Pine Script v6 indicator that reproduces the Williams Money Flow Index (WMFI) from StockCharts. Paste it into the Pine Editor and add it to a daily or weekly chart. It draws a green line at 74 and a red line at 26.

### Formula

```
ratio = sum(close - open, 13) / sum(high - low, 13)
index = 100 * (highest(ratio, 100) - ratio) / (highest(ratio, 100) - lowest(ratio, 100))
```

The ratio measures how much of the last 13 bars' range was covered by the open-to-close moves. The index inverts it and scales it against its own 100-bar range. A high reading means recent bars have mostly closed below their opens. The same 13 and 100 bar lengths apply to daily and weekly charts.

**Volume is not used.** The recovered formula uses price only. Weighting each bar by volume made the fit worse on every chart tested, so the optional "Weight by volume" input is off by default.

### Two normalization modes

- **Current (rolling)**, the default. Each bar uses the 100-bar high and low ending on that bar. This matches the October 2026 StockCharts SharpCharts and stays between 0 and 100.
- **Legacy ACP.** For a bar that sits `d` bars before the last bar on the chart, the 100-bar window ends `d` bars earlier still. This reproduces the 2020–2024 StockChartsACP charts, including readings above 100 and below 0. The latest bar has the same value in both modes.

In both modes the plotted index is clamped to 0–100, and invisible plots at 0 and 100 keep the pane scale anchored to that range. The fit figures below were measured before this clamp was added.

### Fit quality

Each reference line was digitized from the chart image and compared with the formula computed on Yahoo Finance OHLC data. MAE is the mean absolute error in index points.

| Chart | Mode | Bars | Correlation | MAE | MAE with volume weighting |
|---|---|---|---|---|---|
| TSLA weekly, Aug 2022–Aug 2023 | Legacy | 54 | 1.000 | 0.18 | 3.93 |
| MSFT daily, Feb–Aug 2023 | Legacy | 139 | 0.999 | 0.61 | 4.27 |
| QQQ weekly, 2018–2024 | Legacy | 288 | 0.992 | 3.06 | 8.54 |
| Dow Jones weekly, 2017–2024 | Legacy | 352 | 0.986 | 3.09 | 6.10 |
| NVDA weekly, 2018–2024 | Legacy | 296 | 0.997 | 1.78 | 5.27 |
| IBM weekly, 2016–2020 | Legacy | 232 | 0.981 | 3.29 | 9.39 |
| EXPE weekly, 2023–2026 | Current | 158 | 0.998 | 1.07 | 7.98 |
| WMT weekly, 2023–2026 | Current | 158 | 0.998 | 1.37 | 7.50 |
| SMH daily, Oct 2025–Oct 2026 | Current | 251 | 0.988 | 2.91 | 7.22 |

The latest readings match closely: TSLA 55.94 vs 55.94, MSFT 81.83 vs 81.84, Dow Jones 16.93 vs 16.93, SMH 59.03 vs 59.04. The larger errors come from low-resolution images where each bar is only about 3 pixels wide.

### Limits

- This is a reconstruction from chart images. StockCharts does not publish the formula.
- The default mode does not trace the 2023 TSLA and MSFT references exactly (MAE 2.7 and 9.6). Switch to Legacy ACP to match those charts.
- Legacy ACP repaints. Its historical values change whenever a new bar is added, so it is unsuitable for backtesting. It can look back at most 5,000 bars.
- The formula was found by searching on these charts, so the table is not a fully independent test. The near-exact match with two round parameters across nine charts makes overfitting unlikely.
- Standard MFI, Chaikin money flow and volume-weighted Williams A/D were also tested. Even inverted, their correlations were around 0.6–0.8.
- Differences in data feeds, dividend adjustment and weekly bar boundaries can shift readings by a point or so.
- The Pine script was syntax-checked but has not been run inside TradingView.
