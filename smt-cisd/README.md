# SMT + CISD Alerts (1H / 4H / Daily)

A TradingView indicator (Pine Script v5) that alerts when an SMT divergence is followed by a CISD on the 1H, 4H or Daily timeframe.

## What counts as a signal

1. **SMT.** At a confirmed swing low, one of the two symbols takes out its previous swing low and the other does not (bullish). The mirror at swing highs is bearish.
2. **CISD.** After that swing, a candle closes back through the open of the first candle of the last run of opposite candles.
3. The CISD must close within `Max bars from SMT swing to CISD` bars (default 10), and price must not have traded through the SMT swing first.

Signals only use closed candles of the signal timeframe, so they do not repaint. A signal prints at the open of the candle after the one that completed it.

## Comparison pairs (automatic)

| Chart | Compared with |
| --- | --- |
| XAUUSD | XAGUSD |
| NASDAQ (NAS100, US100, USTEC, NQ, NDX) | S&P 500 (SPX500, US500, ES, SPX) |
| EURUSD | GBPUSD |
| AUDUSD | NZDUSD |
| USDJPY | USDCHF |
| USDCAD | DXY |

Each works in both directions and uses the same broker as the chart. The table in the top right corner shows which symbol is being used. If your broker names things differently, pick the symbol yourself in the settings.

## Install

1. Open TradingView, then the Pine Editor.
2. Paste the contents of `smt_cisd_alerts.pine`, save, and click **Add to chart**.
3. Use a chart timeframe of 1H or lower so all three timeframes are active. On a 4H chart the 1H signals are switched off, and on a Daily chart only Daily runs.

## Inputs

- **1H / 4H / Daily**: which timeframes to watch.
- **Comparison symbol**: leave empty for the automatic pair, or choose your own.
- **Manual symbol is inversely correlated**: turn on for a manual symbol that moves opposite to the chart.
- **Forex: compare with DXY**: use the dollar index instead of the paired currency.
- **Swing length, left / right bars**: how swings are detected (default 3 and 2).
- **Max bars from SMT swing to CISD**: how long an SMT waits for its CISD.
- **Also mark SMT on its own**: show SMTs that have no CISD yet.

## Alerts

Alerts are per symbol, so create one on each chart you want to watch (XAUUSD, NAS100, each forex pair).

1. Click **Alert**, and set **Condition** to `SMT+CISD`.
2. Choose **Any alert() function call** to get every timeframe and direction in one alert, with a message such as `Bullish SMT + CISD on 4H | XAUUSD vs OANDA:XAGUSD`.
3. Or pick a single condition such as `SMT + CISD: 4H bullish` and set it to **Once per bar**.
