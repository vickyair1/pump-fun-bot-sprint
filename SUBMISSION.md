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

## SUBMITTED — round 1 (~05:43 WIB 25 Nov)

- Submission ID: 01a20fb9-ef43-754e-bead-53960897ad02
- Claim code: AF-QD6RE-1FT2E-JHY6Z-VA7DA
- Repo: https://github.com/vickyair1/pump-fun-bot-sprint
- GitHub HEAD: dc35ba311c3da55ec396ad1928ae7d39ba005993 (2 upload commits; all 7 files byte-verified MATCH via raw.githubusercontent sha256; About website + makefun topic set)
- Local HEAD: a57a7b31d80c73235562761be01ef0d6ad3b9bf6 (bot code = graded 60db49a1)
- Bundle: transcripts-r2.tar.gz sha 731f79761660c3d96cc7564e3d58effbc4ed8905b7b4f2a940dbcddaf582548f (290,257 B; re-bundled by parent with 2 usage rows)
- Check (parent re-check vs a57a7b31): 14 passed / 0 failed / 5 skipped
- Intake verified ~05:44 WIB: stage checked, 29 checks, 0 fails. Counts from round 1 of 3 (cutoff 08:17 WIB 26 Nov); final deadline 15:00 WIB 28 Nov. $2 (1st $1 / 2nd $1).
- Signed by wallet AJ6R81BwLLwSsM1pZWEphUNe6jwpoKSFmhXXEEeEa91f.
- Dev grade-local: +1.7569 SOL, 164 trips / 164 coins, max DD 0.0461, deterministic.

## V2 — improvement push (27 Nov ~22:35–23:30 WIB, worker 2)

Lever (swept on the local sim, 60+ combos, then official grade-local):
- Tier A creator cap 2.5 → **1.9 SOL** (drops big-creator coins whose early
  flow is the creator's own exit liquidity): +1.96 → +2.46 SOL at Tier B 0.01.
- Tier B stake 0.05 → **0.01 SOL** (guardrail floor): v1 Tier B bled ~0.3 SOL
  for no extra trips.
- Rejected levers (all lost money on the dev tape): TP +30/+50/+100%
  (−0.73…−1.20 SOL), pyramid-age extension to 30–120 slots (−1.2 SOL),
  wider age/reserve/buyer windows, bigger stakes, late-entry ages 10–15.
  The tape rewards only fast +20% scalps on fresh curves; holding longer or
  sizing bigger loses.
- Live board is BLIND: rank 1/2 scores are not exposed by any API endpoint
  (rounds/board returns only ±5 around our entry; leaderboard endpoint
  returns cross-competition rows). Round 2: rank 67 = 1.916 SOL, rank 72
  (us) = 1.757 SOL, rank 77 = 1.632 SOL. Top-2 bar is therefore
  UNKNOWABLE; +2.48 dev would sit ~rank 45–55 on the round-2 density, and
  the final (round 3) grades a NEW 6h tape recorded after entries close, so
  no dev number can validate a top-2 landing. The resubmit is justified
  because v2 strictly dominates v1 on every 6h quarter with the same
  guardrail margin — it raises expected final score, it does not claim a
  validated top-2 rank. Prize is top 2 only ($1 + $1).
- Dev grade-local v2 (official, process driver): **+2.4800 SOL**
  (2,480,036,780 lamports), 159 trips / 159 coins, max DD 0.0373, win rate
  29.6%, Sharpe 0.44, Sortino 1.90, 90% interval [+0.889, +4.244] SOL,
  action_log_sha256 2c96b5b777e943c20963e1110cb0035cee6f786fdf7dbe68c94da97283c248bc,
  result_sha 930903044399f0b3d60c845a9fad791eadeb820d33b6711c6e35b39e922b2b27.
  Per-quarter PnL v2 [0.17, 0.12, 1.67, 0.50] vs v1 [0.11, −0.03, 1.25, 0.41];
  worst rolling 6h window 25 trips (guardrail ≥ 20).
- Quota (checked 27 Nov ~22:40 WIB): hard_limit left 39, day left 5,
  can_submit true, blind_round_slot available.
- Local HEAD (v2, to mirror): f7aece59706c2687227c69a9f4a41bf768070fce
  (SUBMISSION.md record commit; bot code = graded 04074826019abd44bdd7386961a7263300cf39e3,
  only SUBMISSION.md differs; check vs f7aece5: same 14 pass / 1 fail
  thinking_priced / 5 submission / 4 skip)
- Bundle: transcripts-r2-v2.tar.gz sha
  afc6c806b430fb873d541236a48059b5c77676e4846d82d8356beea6429133cb
  (4 sessions: round-1 76e51fa4 + 91ec3bb1, parent 8b56f892, this worker
  5864a756; prompt-file = cron standing-order prompt, origin scheduled)
- Check vs 0407482: 14 passed / 1 failed / 5 submission / 4 skipped.
  Only failure is thinking_priced (0 usage rows — usage rows are written
  only when a run completes, so a subagent cannot attach them mid-run).
  PARENT MUST RE-BUNDLE after this run completes: pull usage rows from
  muse.db for sessions 76e51fa4, 91ec3bb1, 8b56f892, 5864a756, re-bundle
  with --muse-usage, and re-run `check` until thinking_priced passes.
  Do NOT submit this bundle as-is. thinking_reproduces PASSES with the
  4-session bundle (failed at 15.4% with 2 sessions — round-1 sessions
  authored the bulk of the repo).
- Git push from this machine does NOT work (no GitHub credentials:
  "could not read Username for 'https://github.com'"). Mirror via the
  browser /upload route as in round 1; remote `origin` added locally for
  reference only. GitHub HEAD after mirror: (filled by parent)
- Submission ID / claim code (round 2): (filled by parent on submit —
  Force_Last rule: the new entry REPLACES the round-1 entry)
