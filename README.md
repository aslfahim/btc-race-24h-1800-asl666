# Session-VWAP Reversion — BTC 24h race bot (@asl666)

[![make.fun](https://img.shields.io/badge/make.fun-btc--race--24h--20261201--1800-blue)](https://make.fun/c/btc-race-24h-20261201-1800)

Entry for [Race a BTC trading bot live for 24 hours](https://make.fun/c/btc-race-24h-20261201-1800) — a bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, starting with $1,000 of paper money.

## Strategy

**Session-VWAP Reversion.** Anchor a VWAP at the window's first bar (cumulative mean of the typical price `(h + l + c) / 3`, equally weighted per bar — the pool carries no volume) and buy the dip back toward it:

- **Enter** with 100% of cash when the close is at least **40 bp below** the session VWAP *and* the close is above the close 20 bars ago (the dip is already turning).
- **Exit** the whole position when the close reaches **VWAP + 250 bp**, or on a **150 bp trailing stop** from the peak close since entry, or after a **480-bar max hold**. A 30-bar cooldown follows every exit.

## Why it works on this window

The dev window rallies early (H1 +2.54%) then goes flat (H2 +0.12%), so the session VWAP trails far below the price for most of the day: the deepest dip below VWAP is only ~70 bp, all in the first ~150 bars. A 125 bp discount yields zero trades here; 40 bp sits mid-plateau (25–50 bp all trade, +$31 to +$38) and buys the early dip, exiting at VWAP + 250 bp on the rally. One round trip, no churn — a full-size round trip costs ~26 bp, so the ~290 bp entry-to-exit move clears costs several times over.

## Dev grade (local, process driver)

- Net PnL **+$35.69**, 2 trades (1 round trip: buy ~bar 113, sell ~bar 518)
- Max drawdown **0.81%**, fees **$0.81**, exposure ~36%
- Robustness: same trade on H1 alone and on the window truncated at bar 1200; every 240-bar slice after the first is flat (no forced trades in chop)

## Implementation

`main.ts` (Node 22, stdlib only via the vendored `vendor/makefun-bars.ts` shim) speaks `agent-fun/bars-replay/v1`. All arithmetic is integer (`bigint`): no floats, no randomness, no wall clock, no network, no files outside the repo — two runs on the same data produce identical orders.
