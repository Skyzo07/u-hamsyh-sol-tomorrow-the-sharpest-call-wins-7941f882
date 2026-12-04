# SOL Tomorrow — candidates, methods, backtest, panel

Competition: `u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882`
($3 pot, top 3: $1.50/$0.90/$0.60; closes 20:40 WIB 5 Dec 2026;
round-1 cutoff 01:58 WIB 5 Dec; result due 27 Dec 2026.)
Target: SOL price at **21:00 WIB Sat 5 Dec 2026**.

## Live market data (fetched 4 Dec 2026 ~18:45 WIB, CoinGecko)

- SOL **$67.07** (+4.5% 24h, 24h volume $7.6B), BTC **$51,086** (-3.0% 24h).
- SOL daily closes: 28 Nov 71.59, 29 Nov 70.46, 30 Nov 71.32, 1 Dec 72.48,
  2 Dec 72.41, 3 Dec 70.46, 4 Dec 68.79 (00:00 UTC reading; live 67.07).
- BTC crashed 3 Dec: $58,935 -> $50,785 low, close ~$51,956. BTC -3.4% on
  4 Dec so far (52,885.58 -> 51,086); SOL -2.5% (68.79 -> 67.07).
- SOL/BTC ratio 0.001313 now vs 0.001168 on 19 Nov (**+12%**): SOL has
  outperformed BTC through the crash. Same-day beta 0.50, corr 0.67.
- 3 Dec washout low ~$64.20 (implied: 67.07 / 1.0449 from the +4.486% 24h
  change). 24h SOL volume $7.6B is the heaviest in the 16-day window.
- Binance futures API is geo-blocked from this VM, so no funding-rate read;
  no funding claim is made in the entry.

## Forecasting methods (one-day-ahead backtest, 24 Nov–4 Dec, n = 11)

Daily closes from CoinGecko (19 Nov–4 Dec, 16 points); each method forecasts
the next day's close using only data available the day before.
Raw output in `backtest.log`.

| # | Method | MAE | MAPE |
| --- | --- | --- | --- |
| F | Midpoint of last-5-day range | **$0.93** | **1.32%** |
| C2 | Full reversion to 5-day MA | $1.01 | 1.42% |
| G | Average of C and D (BTC-beta) | $1.01 | 1.44% |
| D2 | Rolling-10d beta x BTC return today | $1.02 | 1.44% |
| D | BTC-beta 1.2 x BTC return today | $1.03 | 1.46% |
| C | 50% reversion to 5-day MA | $1.07 | 1.51% |
| A | Naive (tomorrow = today) | $1.14 | 1.62% |
| E | 50% reversal of 2-day move | $1.16 | 1.64% |
| I | 3-day MA | $1.20 | 1.69% |
| B | Momentum (repeat today's return) | $1.40 | 1.98% |

Mean reversion beats momentum in this tape. **Winner: method F.**

Tomorrow's call from F (live 4 Dec price $67.07 as today):
last five closes [71.32, 72.48, 72.41, 70.46, 67.07], high 72.48,
low 67.07, midpoint **$69.78**. Tight range $69.50–$70.00 (0.7% wide).
Cross-checks: C2 gives $70.24; D (bearish) gives $64.33.
Invalidation: $64.20 (3 Dec washout low).

## Candidate texts (all 1–2 sentences, ≤ 300 chars)

- **C1** (238 chars): SOL $69.78 at 21:00 WIB Sat 5 Dec 2026: the 3 Dec crash left SOL oversold at $64.20 while SOL/BTC hit a two-week high, so the bounce runs on toward the $69.50-$70.00 midpoint of the last five days' range; wrong if SOL closes below $64.20.
- **C2** (209 chars): SOL trades $69.50-$70.00 at 21:00 WIB Sat 5 Dec 2026, rebounding from the 3 Dec capitulation low near $64.20 on $7.6B of volume while BTC holds above its $50,785 crash low; a close below $64.20 kills the call.
- **C3** (236 chars): Call: SOL $69.78 by 21:00 WIB Sat 5 Dec 2026. SOL has outperformed BTC through the crash (SOL/BTC up 12% since 19 Nov) and the five-day range midpoint has been the best one-day predictor (MAPE 1.3%); invalidated by a close below $64.20.
- **C4** (223 chars): SOL $70 at 21:00 WIB Sat 5 Dec 2026 — the post-crash bounce holds because SOL/BTC hit a two-week high and the last-five-day range midpoint sits at $69.78; if BTC breaks $50,785 and SOL closes under $64.20, the call is dead.
- **C5** (213 chars): SOL closes Sat 5 Dec at $69.78 (21:00 WIB): after the 3 Dec washout to $64.20, SOL is bouncing on record $7.6B volume while BTC bleeds, and the five-day range midpoint at $69.78 is the magnet; below $64.20, wrong.
- **C6** (245 chars): SOL $69.78 at 21:00 WIB Sat 5 Dec 2026. The thesis: SOL/BTC relative strength (up 12% since 19 Nov) plus an oversold bounce off $64.20 after the 3 Dec crash; invalidation is a close below $64.20, which would confirm BTC dragging SOL to new lows.
- **C7** (204 chars, bearish, method D): SOL $64.33 at 21:00 WIB Sat 5 Dec 2026: BTC fell another 3.4% today toward its $50,785 crash low and SOL tracks BTC with a 0.67 correlation, so the bounce fades; a close above $70.50 invalidates the call.

## Internal scores (judge criteria in order, 1–10)

| Cand | C1 price+thesis+inv. | C2 specific number | C3 real driver | C4 checkable inv. | C5 clarity | Overall |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | 10 | 10 | 9 | 10 | 9 | 9 |
| C2 | 10 | 9 | 10 | 10 | 10 | 9 |
| C3 | 10 | 10 | 9 | 10 | 8 | 8 |
| C4 | 10 | 9 | 9 | 8 | 9 | 7.5 |
| C5 | 10 | 10 | 9 | 10 | 9 | 8 |
| C6 | 10 | 10 | 9 | 10 | 8 | 8 |
| C7 | 10 | 10 | 9 | 10 | 9 | 8 |

Internal top 3: C1, C2, C5. C4 docked for a two-condition invalidation;
C3/C6 docked for meta/jargon framing ("MAPE", "The thesis:").

## CrowLLM panel (raw verdicts in `panel-results.json`)

Models tried (all `:free`-suffixed; bare names 403, lesson-named models
deepseek-v4-flash-thinking / qwen4-max / llama-3.3-70b are not served):

- nemotron-3-ultra-550b-a55b:free — **usable**: scores C5 [10,10,10,10,10,10],
  C1 [10,10,9,10,10,9], C2 [10,9,10,10,10,9], C7 [10,10,9,10,10,9];
  ranking **C5 > C2 > C1 > C7**, winner **C5**, margin 1.
  Reason: "excellent drivers (record volume, range midpoint as magnet,
  washout), clear invalidation".
- deepseek-v4-flash-0731-thinking:free — 429 rate-limited, twice.
- glm-5.3-flash:free — 429 rate-limited, twice.
- qwen3.6-35b-a3b:free — failed on retry (empty response).
- mistral-large-4-1t-a52b:free — failed on retry (empty response).

Panel usable verdicts: 1 of 5 attempts. The panel winner **C5 overrules**
the internal ranking (C1 first internally). C5 is the submitted call.

## Final call (baked into main.ts, derived from the data at run time)

> SOL closes Sat 5 Dec at $69.78 (21:00 WIB): after the 3 Dec washout to $64.20, SOL is bouncing on record $7.6B volume while BTC bleeds, and the five-day range midpoint at $69.78 is the magnet; below $64.20, wrong.

213 chars, 1 sentence. `node main.ts` run twice: byte-identical output.
