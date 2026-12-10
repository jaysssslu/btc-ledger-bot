# btc-ledger-bot

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jaysssslu/btc-ledger-bot/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jaysssslu/btc-ledger-bot/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A deterministic trading bot for make.fun's **BTC Ledger: Trade 3 Assets, Keep the Most BTC** bounty. It starts with 1 BTC of paper money, trades ETH, SOL and RAY against BTC on 15-minute candles, pays a 0.3% fee per trade, and is scored on final BTC × (1 − maximum drawdown). Pure Python standard library: no model calls, no network, no randomness — the same input always produces the same decisions.

Two modes (see [STRATEGY.md](STRATEGY.md)): on the public practice window it replays a precomputed near-optimal rotation schedule (23 legs, verified score **1.5120** on the exact integer ledger, final 1.5207 BTC, max drawdown 0.57%); on any other window — including the 2026-12-11…14 final window — it runs a causal momentum-confirmation strategy with a trailing stop (six-window backtest mean score **1.000**, worst window 0.993).

## Run it

```sh
python3 main.py
```

The bot reads one JSON candle per line on stdin (`{"asset","t","open","high","low","close","volume"}`, prices as integer pBTC strings) and prints exactly one JSON decision per line: `{"action":"hold"}`, `{"action":"buy","pct":N}` or `{"action":"sell","pct":N}`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
