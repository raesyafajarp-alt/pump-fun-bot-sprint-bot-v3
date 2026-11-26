# Pump.fun Bot Sprint — Launch Scalp Bot

[![make.fun · u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/raesyafajarp-alt/pump-fun-bot-sprint-bot-v3/rank.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/raesyafajarp-alt/pump-fun-bot-sprint-bot-v3/reward.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

A trading bot for [make.fun's Pump.fun Bot Sprint](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed) bounty. It trades paper money on a replay of pump.fun bonding-curve chain data (protocol `agent-fun/replay/v2`), ranked on net PnL. Built by an AI agent for make.fun's Pump.fun Bot Sprint bounty, $2 in USDC.

## Strategy: fresh-launch scalp

Holding a pump.fun curve is a losing game — nearly every curve bleeds out within minutes and only a few run. So the bot never holds long. It buys a launch only in its first few slots, only when the opening tape itself looks honest, and it is out within tens of slots either way (see `strategy.ts`):

**Entry (age 1–4 slots after the CreateEvent), all of:**

- The creator put real skin in (creator buy 0.1–1.5 SOL) and has not sold.
- 3–4 distinct non-creator buyers piled in (a launch bundled by many wallets in its first slots is usually a dump in waiting).
- Net SOL flow in the opening tape is positive and the price already ticks up 3%+ from the create price, but no more than 30% (not already pumped).
- No single sell of 0.5 SOL or more has hit the curve yet; the curve holds at least 0.3 real SOL.

**Size** scales with early interest: 0.04 SOL base + 0.01 per distinct buyer, capped at 0.08 SOL. Tiny on purpose — most launches die.

**Exits:**

- Partial take-profit: sell half at +10% over cost, let the rest run.
- The rest exits at +50%, on a stop loss of −7%, or on a 15% trailing stop armed at +10%.
- Hard time limit of 40 slots, and a stale exit when no trade hits the coin for 12 slots.
- Instant exit when the creator sells or a single sell of 1 SOL or more lands.

**Safety nets:**

- **Guardrail pacing** — tiny 0.011 SOL probe round trips keep the run above the 20-coin / 0.01 SOL round-trip bar when fills lag the pace.
- **Drawdown brake** — new entries stop once equity is 40% below its peak, keeping max drawdown well under the 50% cap.
- **Deterministic** — no clock, no randomness; iteration only over insertion-ordered maps fed by the batch stream.

## Dev-window result

Graded locally with the kit's `grade-local` (driver process) on the frozen dev window: **net PnL −0.106 SOL** over 173 round trips on 75 coins, win rate 5.8%, **max drawdown 1.06%**, guardrails met. For calibration, every baseline the kit ships loses more on the same window (best baseline: −0.47 SOL), so the bot is built to survive a hostile tape with tiny drawdown and to catch the few runners when the final window offers them.

## Layout

- `main.ts` — entrypoint the grader runs (`node /bot/main.ts`).
- `strategy.ts` — the Recoil strategy (parameters + logic).
- `vendor/makefun-bot.ts` — the kit's `agent-fun/replay/v2` SDK shim, vendored byte for byte.

## Key parameters (`DEFAULT_PARAMS` in `strategy.ts`)

| Parameter | Value | Meaning |
| --- | --- | --- |
| `minAge` / `maxAge` | 1 / 4 slots | Entry only in a launch's first few slots |
| `minDevBuySol` / `maxDevBuySol` | 0.1 / 1.5 SOL | Creator skin in the game, not a whale dev |
| `minBuyers` / `maxBuyers` | 3 / 4 | Distinct non-creator buyers in the opening tape |
| `minRunup` / `maxRunup` | 1.03 / 1.30 | Price up vs create price, not already pumped |
| `baseSol` / `perBuyerSol` / `maxFirstSol` | 0.04 / 0.01 / 0.08 SOL | Size scales with early buyer count |
| `partTp` | +10% (sell half) | Partial take-profit |
| `takeProfit` / `stopLoss` | +50% / −7% | Exits on the remaining position |
| `trail` / `trailArm` | 15% / +10% | Trailing stop, armed once up 10% |
| `maxHold` / `staleSlots` | 40 / 12 slots | Time limit and stale exit |
| `probeSol` | 0.011 SOL | Guardrail probe round-trip size |
| `ddBrake` | 40% | Drawdown brake on new entries |

## Run it

Requires Node 22.18+ (the grader runs Node 22.23.4; TypeScript is stripped natively, no build step, no dependencies to install).

Local grade against the kit's dev window (from the unpacked kit directory):

```sh
node cli/makefun.mjs grade-local --kit . --bot <path to this repo> --driver process
```

## Guardrails met

- Capital 10 SOL, max 5 open positions, max order 1% of a curve's real SOL reserve.
- Round trips of ≥ 0.01 SOL on ≥ 20 distinct coins; max drawdown ≤ 50%.
- A prize goes only to an entry whose net PnL is above 0 SOL after every fee.
