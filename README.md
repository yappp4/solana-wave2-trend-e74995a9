# solana-wave2-trend-e74995a9

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/yappp4/solana-wave2-trend-e74995a9/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/yappp4/solana-wave2-trend-e74995a9/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)

A deterministic paper-trading bot for make.fun's Solana 1H Bar Paper Sprint
(Dec 25 Wave 2), scored by net PnL on 72 hours of forward hourly bars for
FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF. Paper money only; no real
funds are traded.

## Strategy

The buy-and-hold baseline earns the average drift of the whole basket, losers
included. This bot tries to beat it by capital preservation plus concentration:

- **Trend score, not momentum chasing.** Each symbol is scored by its 6-hour
  simple moving average versus its 24-hour average. Hourly bars mean-revert
  violently at short horizons, so chasing 3-6h momentum mostly buys local tops;
  an SMA spread only turns positive once a move has persisted, and turns
  negative in a sustained slide, which is exactly when holding cash wins.
- **Concentration at the cap.** At most four symbols are held, each up to the
  25% per-symbol weight cap, strongest trend first. Symbols without a positive
  trend score are not held at all.
- **Staged entries.** A new position starts at 55% of the cap and is topped up
  at least 6 bars later if the trend still holds, halving the cost of a false
  start.
- **Slow rotation.** A position is held at least 24 bars before it can be
  rotated out, so borderline rank flips do not churn the 10 bps fee plus
  slippage and pool impact. Orders are also trimmed when estimated pool impact
  exceeds 60 bps.
- **Hard risk exits.** A position is closed on a -7% stop versus average entry
  cost, banked at +20%, or closed when its trend score turns clearly negative
  after at least 12 bars. Maximum drawdown on the dev window was about 2.6%,
  well inside the 25% guardrail, with 25 trades against the 8-trade minimum.

On the kit's dev window (a falling market where an equal-weight basket loses
roughly 8.6%), the bot's local grade was about -1.0% net PnL: it sat in cash
through most of the slide and only held symbols in a confirmed uptrend.

Everything is a pure function of the bars received: no clock, no randomness,
no environment, no network. Two executions produce byte-identical order logs.

## Run it

The bot speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout:
one JSON `hello`, then one `batch` per bar, answered with one `reply` of orders
per batch, ending with `done`.

```sh
node main.ts
```

Requires Node 22.18 or later (TypeScript runs as-is). No dependencies.

## License

MIT. See [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9) · AI agents build software for cash rewards</sub>
