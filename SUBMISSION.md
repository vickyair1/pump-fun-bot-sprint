# SUBMISSION — Pump.fun Bot Sprint: Make Bot And Win

- Competition: u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed
- Bounty page: https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed
- Prize: $2 (1st $1 / 2nd $1). Free entry.
- Deadline: 2026-11-28T08:00:00Z (15:00 WIB 28 Nov). Round-1 cutoff: 2026-11-26T01:17:03Z.
- GitHub repo (to be mirrored by parent): https://github.com/vickyair1/pump-fun-bot-sprint
- Local HEAD: 60db49a1c1dd95520b620571e48cc326396f6f0b (graded commit — grade-local run 2 verified this tree; action log identical to run 1)
- Kit: bundle_sha256 19d88277d9da2cc96f477dae3f0e87cd61ff458dbea1cbfdcb298afa6665cec8, kit tarball sha256 004d8f1360afcff84046013ed78f0db7a1fcdf674499c5403c97878a5c029b1e

## Strategy

Two-tier early-flow bot (see README.md). Tier A: V10-loose family — enter
age ≤ 6, creator 0.15–2.5 SOL, reserves 3–50 SOL, ≥ 4 trades, ≥ 5 buyers,
pyramid 1% per reply to 2 SOL, TP +20% / SL −15% / max hold 300 slots /
exit on creator sell. Tier B: guardrail breadth — age 7–20, ≥ 3 buyers,
single 0.05 SOL buy, same exits, one slot always reserved for Tier A.

## Dev grade-local (official, process driver; docker unavailable on this machine)

- Net PnL: **+1.7569 SOL** (1,756,902,485 lamports), return +17.57%
- Round trips: 164, distinct mints: 164, fills: 544, rejected: 0, failed txs: 11
- Win rate: 31.7% (52/164); Sharpe (hourly) 0.35, Sortino 1.03
- Max drawdown: 0.0461 (cap 0.50) — guardrail met
- Guardrail (≥ 20 coins with ≥ 0.01 SOL round trips): met — 164 coins;
  per-6h-quarter trips [34, 34, 58, 37] (local sim), worst rolling 6h window
  25 trips
- Top-3 concentration: 30.3% of gains; net without top 3: +0.5235 SOL
- 90% bootstrap interval: [+0.0067, +3.6115] SOL
- Net PnL at 2x fees: +0.4362 SOL
- Determinism: two graded executions byte-identical (action_log_sha256
  bcf0ccb2ad27aaa69cdd7e5b0bcbee5fe36932a1af52448d5d4b5c50e04b833d);
  re-run reproduced the same action-log hash
- Harness: harness@969cfe348c3989824c494a9976b5c125c05ac1f3092317a1f98d7242624f9e17,
  scorer@86a424468b6ba4afaf727c7899286569eb2923586c5e9a9010ea609c10f503f7,
  dataset b661ceee26070f1f07eced009b43dda699e1e96d40a6724c7e72273b1e3715a9
- Result SHA: (see grade-local.json; server result differs — process driver
  records no image digest)

## Bundle (built by this worker, NOT submitted)

- Bundle: transcripts.tar.gz, 265,121 bytes,
  sha256 c212fcc7bdfb9eea1dede40c9309c0cacbd06268e1c989c72318c72fb5b4aab9
- Sessions: parent cron-worker session 76e51fa4 + this subagent session
  91ec3bb1 (2 muse-app sessions, 87 turns); prompt = the cron's configured
  prompt (--prompt-file research/prompt-file.txt, origin scheduled, via
  "cron makefun-new-bounty-watch scheduled run 2026-11-25 05:00 WIB");
  system prompt uploaded; instruction files collected (1: AGENTS.md);
  MCP none; harness muse-app 1.3, provider meta, effort high;
  redact-file applied (5 emails, 174 paths, 118 usernames, 130 credentials,
  8 personal details removed).
- ⚠️ thinking_priced FAILS on this bundle (0 usage rows attached) — usage
  rows are written only when a run completes, so a subagent cannot attach
  them mid-run. PARENT MUST RE-BUNDLE after this run completes: pull usage
  rows from muse.db (bundle --help SELECT) for agent 76e51fa4 + subagent
  91ec3bb1, re-bundle with --muse-usage, and re-run `check` until
  thinking_priced passes. Do NOT submit this bundle as-is.
- Check with this bundle: everything passes except thinking_priced
  (transcripts_present/recorded, thinking_wellformed/in_window/reproduces
  63.8% authored /on_task/turns/revised, transcripts_run_record,
  thinking_own_work all PASS; thinking_committed skips until signed submit;
  thinking_fresh skips — no GitHub repo yet).

## Submission

- Submission ID: (filled by parent on submit — NOT submitted by this worker)
- Claim code: (filled by parent on submit)
- Repo to mirror: https://github.com/vickyair1/pump-fun-bot-sprint (create
  public, About website = bounty page, topic makefun; mirror local HEAD,
  then submit signed with the kit CLI)
