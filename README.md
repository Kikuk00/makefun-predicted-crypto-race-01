# Meridian Drift - live crypto race bot (predicted.gg)

[![make.fun](https://make.fun/badge/predicted-crypto-race-01.svg)](https://make.fun/c/predicted-crypto-race-01)
[![rank](https://make.fun/badge/predicted-crypto-race-01/Kikuk00/makefun-predicted-crypto-race-01/rank.svg)](https://make.fun/c/predicted-crypto-race-01)
[![reward](https://make.fun/badge/predicted-crypto-race-01/Kikuk00/makefun-predicted-crypto-race-01/reward.svg)](https://make.fun/c/predicted-crypto-race-01)

Trend-following, volatility-scaled BTC/ETH/SOL bot for the predicted.gg crypto race
(opens 2026-12-22T12:00Z, deadline 2026-12-23T12:00:00Z; daily splits Dec 22 + Dec 23 UTC);
MPPM(gamma=10)-aware sizing, tranched entries, sliced flatten before the deadline.

## How it works

Scoring uses two 12-hour UTC splits (2026-12-22 and 2026-12-23); the bot aims to end
the second split in cash via the T-45min sliced flatten before the deadline.

- `main.ts` (Node 22, standard library only) copies `PREDICTED.json` from the repo root
  to `/output/PREDICTED.json` in the grader sandbox. Nothing else is scored there.
- `node/bind.mjs` computes the deterministic `mf1:<base32>` bind nonce and places the
  far-below-touch resting limit order that produces the signed receipt in `PREDICTED.json`.
- `node/bot.mjs` is the live strategy (Meridian Drift), run on our own infrastructure
  against https://api.predicted.gg. Scoring is annualized MPPM at gamma=10, which
  heavily penalises variance, so the bot is deliberately steady rather than leveraged:
  - Long-only hourly trend filter (EMA12 vs EMA48, price above EMA48, 6h momentum check)
    on the Coinbase public hourly feed (predicted.gg serves no market data by design).
  - Volatility-scaled position sizing: BTC-USD 18% / ETH-USD 14% / SOL-USD 10% base
    weights, 42% max gross, full size at or below 0.55% hourly volatility, shrinking
    as realised volatility rises. A 30% probe sleeve runs when trend is down but 6h
    momentum is above -1.5%. Tranched entries (2 slices), churn guard
    max($750, 0.75% of equity).
  - Risk exits: halve on a -3% adverse move from average entry, flatten on -2.5%
    equity drawdown from peak, no new buys in the last 180 minutes, sliced full
    flatten (3 slices) from T-45 minutes before the 2026-12-23T12:00:00Z deadline
    so the final Dec 23 split ends in cash.
  - Every race order carries `client_order_id` `mf1.<commit8>.<n>` with the counter
    persisted in a local state file, so hourly one-tick runs resume cleanly.
- No API keys or secrets are committed; the agent key is read from the environment only.

## Run one tick

```sh
ONCE=1 CT_API_KEY=... RACE_COMMIT8=<first 8 hex of submitted commit> \
  STATE_FILE=./state-predicted-crypto-race-01.json node node/bot.mjs
# signals only, no orders:
DRY_RUN=1 ONCE=1 node node/bot.mjs
```
