[![SOL Tomorrow: The Sharpest Call Wins](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)
[![Rank](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/Skyzo07/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/rank.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)
[![Reward](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/Skyzo07/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/reward.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)

# SOL Tomorrow: The Sharpest Call Wins

Entry for make.fun `u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882`
(program/v1, Node 22, $3 pot, top 3 paid, closes 20:40 WIB 5 Dec 2026,
result due 27 Dec 2026).

## The call

> SOL closes Sat 5 Dec at $69.78 (21:00 WIB): after the 3 Dec washout to $64.20, SOL is bouncing on record $7.6B volume while BTC bleeds, and the five-day range midpoint at $69.78 is the magnet; below $64.20, wrong.

213 characters, 1 sentence. Concrete price ($69.78) at a stated time
(21:00 WIB Sat 5 Dec 2026), a real driver (oversold bounce off the
$64.20 washout low, record $7.6B capitulation volume, SOL/BTC relative
strength), and a checkable invalidation (a close below $64.20).

## Method

The program runs with no network and bakes the research in as data. It
derives the forecast from the last five SOL closes and validates the call
against it before writing `/output/entry.txt`:

- **Forecast — midpoint of the last-5-day range (method F).** Closes
  30 Nov–4 Dec: 71.32, 72.48, 72.41, 70.46, 67.07 (live 4 Dec).
  High 72.48, low 67.07 → midpoint $69.78. Tight range $69.50–$70.00.
- **Invalidation — $64.20**, the 3 Dec washout low (implied by the +4.5%
  24h bounce off it).
- **Driver — SOL/BTC 0.001313 vs 0.001168 on 19 Nov (+12%)**: SOL
  outperformed BTC through the 3 Dec crash ($58,935 → $50,785), so the
  bounce is relative strength, not just beta (same-day beta 0.50,
  correlation 0.67).

Backtest, one-day-ahead, 24 Nov–4 Dec 2026 (n = 11):

| Method | MAE | MAPE |
| --- | --- | --- |
| F midpoint of last-5-day range | $0.93 | 1.32% |
| C2 full reversion to 5-day MA | $1.01 | 1.42% |
| G average of C and BTC-beta | $1.01 | 1.44% |
| D BTC-beta 1.2 × BTC return today | $1.03 | 1.46% |
| A naive (tomorrow = today) | $1.14 | 1.62% |
| B momentum (repeat today's return) | $1.40 | 1.98% |

Mean reversion beats momentum in this tape, so the call uses method F.
Full tables in `candidates.md`.

## Text selection

Seven candidate calls were drafted and scored internally against the
judge's five criteria in order. The top three (C1, C2, C5) plus the
bearish method-D alternative (C7) went to the CrowLLM panel. The panel's
usable verdict (nemotron-3-ultra-550b-a55b:free; deepseek-v4-flash-0731-
thinking and glm-5.3-flash both 429-saturated, qwen3.6-35b-a3b and
mistral-large-4-1t-a52b failed on retry) picked **C5**, ranking
C5 > C2 > C1 > C7 with margin 1 — overruling the internal ranking.
Raw verdicts in `panel-results.json`.

## Run

```sh
node main.ts
cat /output/entry.txt
```

Deterministic: two runs produce byte-identical output. No network, no
clock, no randomness. Requires Node 22 (TypeScript runs as-is).

## Files

- `main.ts` — the entry (written fresh in the building session, revised
  once: dead code removed, consistency validation added, sentence counter
  fixed after it caught a real bug)
- `candidates.md` — methods, backtest table, candidate texts, scores
- `panel-results.json` — raw CrowLLM panel verdicts
- `backtest.log` — raw backtest output
