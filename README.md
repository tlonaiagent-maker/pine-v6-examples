# pine-v6-examples

Three short Pine Script v6 examples for TradingView. Each one is small enough to read in a few minutes. They are for learning, not for trading advice.

| File | Type | What it does |
|---|---|---|
| [scripts/donchian_breakout_alert.pine](scripts/donchian_breakout_alert.pine) | indicator | Draws the highest high and lowest low of the last N bars. Marks closes beyond that channel with L and S labels. Has two alert conditions. |
| [scripts/ema_cross_atr_strategy.pine](scripts/ema_cross_atr_strategy.pine) | strategy | Fast and slow EMA. Long entry on a cross up, with a fixed ATR stop. |
| [scripts/swing_pivots.pine](scripts/swing_pivots.pine) | indicator | Draws pivot highs and lows (K bars on each side) with short lines. |

## How to add a script to a chart

1. Open TradingView and a chart.
2. Open the Pine Editor (bottom panel).
3. Open a `.pine` file in a text editor and copy all of it.
4. Paste it in the Pine Editor and click "Add to chart".
5. Click the gear icon on the script name to change the inputs.
6. For alerts: click the alarm icon, pick the script, then pick the condition.

## Demo results: read this first

The pictures in [images/](images/) are PineTS runs on BTCUSDT 1h bars, the last 90 days (2026-09-27 to 2026-12-26), with a 0.1% fee per side. All three demo runs ended below zero, and buy and hold was also down.

| Script | Demo return | Buy and hold |
|---|---|---|
| swing_pivots | -51.81% | -42.35% |
| ema_cross_atr_strategy | -28.57% | -42.35% |
| donchian_breakout_alert | -22.42% | -42.35% |

These numbers only show that the code runs. They are not a result to expect. This is not a trading signal and not advice. Past chart results do not predict future results.

## Honest limits

- The files were parsed by an independent parser (pynescript 0.3.0). That is a grammar check. It does not check meaning or v6 type rules.
- The files were run in PineTS, an open-source Pine runtime for Node. PineTS is not the TradingView compiler, and it does not model order fills. So the strategy numbers above do not test the fill logic.
- We have not compiled these scripts in TradingView. Paste each one into the Pine Editor once before you rely on it.
- Trading can lose money. You decide, and you carry the risk.

## More

Full pack with proof charts and notes: https://tlonai.gumroad.com/l/pine-starter-pack

## License

MIT. See [LICENSE](LICENSE).
