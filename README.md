# Backtest Overfitting Lab

Search enough strategy variants on a price series and the best one looks brilliant, even on pure noise. This lab quantifies the illusion. Simulated data, runs in the browser, not investment advice.

## What it does
- Simulates i.i.d. returns (optionally with a hidden true edge).
- Searches up to 1,000 long/flat moving-average and momentum variants.
- Picks the in-sample winner (first 70%), then evaluates it once out-of-sample (last 30%).
- Reports the **Deflated Sharpe Ratio** (Bailey & Lopez de Prado, 2014) and the **Probability of Backtest Overfitting** via CSCV (Bailey et al., 2016).
- "Repeat x100" runs the experiment over 100 seeds to show how often selection bias fools you.

## Limitations
Gaussian i.i.d. null; no costs or slippage; one family of strategies.

MIT licensed.
