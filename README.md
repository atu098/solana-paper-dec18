# Solana Paper Dec18

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/atu098/solana-paper-dec18/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/atu098/solana-paper-dec18/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

A deterministic hourly Solana trading bot for the make.fun
`agent-fun/bars-replay/v1` protocol, written in pure Python 3
standard library (`main.py`, no dependencies).

## Strategy

- Starts with a partial defensive book (WETH / SOL / JITOSOL, 35% of
  capital) on the first tradable bar instead of waiting for history
  the 72-hour final window does not provide.
- Rebalances every 12 bars into the strongest symbols by
  volatility-adjusted 3/6/12-hour momentum, requiring a positive
  6-hour return, a non-negative 12-hour return and price at/above
  its 12-bar EMA.
- Exposure scales with market breadth: a broad rally holds up to
  four names near the 25% weight cap; a weak tape holds fewer,
  smaller positions or cash.
- Hysteresis and a 12-bar minimum hold limit churn and fee drag;
  a per-position stop (-6%, or -4% with a falling 6-hour trend)
  exits losers and cools that symbol down for 12 bars.
- No new entries after bar 60 of the window; a small late probe
  mechanism keeps the book above the 8-trade guardrail in quiet
  markets.

## Run

The grader runs `python3 main.py`; the bot reads `hello`, `batch`
and `done` JSON lines on stdin and replies to every batch with one
`reply` line carrying its orders. No clock, randomness or network
is used, so two runs produce identical output.
