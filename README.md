[![u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/vickyair1/pump-fun-bot-sprint/rank.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/vickyair1/pump-fun-bot-sprint/reward.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

# Pump.fun Bot Sprint — two-tier early-flow bot

A Solana trading bot for pump.fun-style bonding-curve markets. It paper-trades
on a replay of pump.fun chain data (agent-fun/replay/v2), starting from 10 SOL.
An entry for [make.fun's "Pump.fun Bot Sprint: Make Bot And Win" bounty](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed).

## Strategy

Two tiers, both fully deterministic (no clock, no randomness — the two graded
executions produce byte-identical action logs).

**Tier A — the money tier.** Enter a fresh curve (age ≤ 6 slots) whose creator
bought 0.15–2.5 SOL, real reserves 3–50 SOL, ≥ 4 trades, ≥ 5 distinct
non-creator buyers, creator has not sold. Pyramid 1% of real reserve per
reply up to a 2 SOL stake while the entry window lasts. Exit everything at
TP +20% of spent, SL −15%, max hold 300 slots, or on creator sell.

**Tier B — the guardrail tier.** The final is a single 6h window and needs
≥ 20 coins with ≥ 0.01 SOL round trips; quiet stretches starve Tier A
(dev-window Q4 yields only 13 Tier-A trips), and missing the guardrail ranks
below every entry that meets it. Tier B therefore takes the same early-flow
shape in the age band Tier A has already left (age 7–20 slots, ≥ 3 buyers,
creator 0.1–3.0 SOL, reserves 3–80 SOL, net flow ≥ 0.5 SOL) but ONE small
buy only (0.05 SOL target, never pyramided) to bank qualifying round trips
on coins Tier A skipped. It only uses a slot when at least one slot is held
in reserve for Tier A, so breadth never crowds out the money tier.

## Dev-window results (official `grade-local`, process driver)

- Net PnL: **+1.7569 SOL** (local simulator: +1.7466 SOL)
- Round trips: 164 across 164 coins, win rate 31.7%
- Max drawdown: 0.046 (cap 0.50)
- Top-3 coins: 30.3% of gains; net PnL without top 3 still +0.5235 SOL
- 90% bootstrap interval: [+0.0067, +3.6115] SOL (lower bound positive)
- Net PnL at 2x fees: +0.4362 SOL (fee-robust)
- Guardrail: per-6h-quarter trips [34, 34, 58, 37]; worst rolling 6h window
  25 trips — above the 20-coin floor in every stretch of the dev window
- Deterministic: two executions byte-identical

## Layout

- `main.ts` — entry point; the grader runs `node /bot/main.ts`
- `strategy.ts` — the two-tier strategy (no dependencies beyond the SDK shim)
- `vendor/agentfun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts`, vendored byte
  for byte (name matches the kit's own pilots)

## License

MIT — see [LICENSE](LICENSE).
