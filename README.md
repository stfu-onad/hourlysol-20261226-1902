# Hourly Solana Trading Bot

[![make.fun bounty](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/stfu-onad/hourlysol-20261226-1902/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/stfu-onad/hourlysol-20261226-1902/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Deterministic regime-rotation bot for hourly Solana bars (`main.ts`, Node 22,
self-contained bars-replay/v1 client). Every 6 hours after a 24h lookback, the
universe's median 24h return picks the regime: broad selloff buys the deepest
relative dips, broad advance buys relative momentum, chop holds cash.
Positions are capped near 24% of equity, sells settle before buys, a 7% stop
exits broken positions, and a half-weight liquid basket is the participation
fallback if no regime triggers by hour 36.
