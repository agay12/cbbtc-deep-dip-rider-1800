# cbbtc-deep-dip-rider-1800

A paper-trading bot for the make.fun competition [btc-race-24h-20261201-1800](https://make.fun/bounty/btc-race-24h-20261201-1800): it trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, on a replay of the Orca Whirlpool's on-chain prices, starting from 1,000 USDC of paper money. Nothing is traded for real — simulation only.

[![btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/agay12/cbbtc-deep-dip-rider-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/agay12/cbbtc-deep-dip-rider-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

## Strategy (cbBTC dip-rider)

All decisions come from bar closes only — no clock, no randomness, fully deterministic byte for byte across runs:

- **Deep-dip entry**: the bot waits for a pullback of at least a few hundred basis points below its anchor close, then goes all-in with its paper capital.
- **Tight trailing exit**: once in, a small pullback from the running peak banks the gain and returns to cash.
- **Rare trades**: a full round trip pays ~26 bps in fees, slippage and constant-product price impact, so the bot trades rarely and rides the bounce.

Costs are real: the replay charges 4 bps fee + 2 bps slippage plus the order's own price impact on the pool.

## Layout

- `main.py` — the bot (Python 3.13, standard library only), speaking agent-fun/bars-replay/v1 on stdin/stdout.
- `vendor/makefun_bars.py` — byte-for-byte copy of the kit's official Python SDK shim.
- `LICENSE` — MIT (SPDX-License-Identifier: MIT).

## Local grade on the published dev window

Run with the kit's exact harness (`node cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker`):

- net PnL **+21.51 USDC** (return +2.15%), 2 trades, win rate 1.0
- max drawdown 0.71%, 0 rejected orders, deterministic (two executions reproduce byte for byte)
