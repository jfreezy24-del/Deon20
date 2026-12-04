# Entry Refinement — is a 60-minute stop worth it?

_Generated 2026-12-04_ · **689** settled signals from 2026-09-10 to 2026-12-04 · 60 days of hourly history

Every signal published on D/W/M structure at confidence ≥ 50 whose "?" bar fell inside the hourly window, resolved twice against the same hourly bars: once with the higher-timeframe stop and once with a stop taken from the low/high of the last 3 intraday bars at the trigger. The trigger and both targets are identical in both columns — the stop is the single difference.

1 symbol(s) skipped: PUMP-USD: PUMP-USD: HTTP 404 from data provider.

> ⚠️ **This is the shortest-horizon report in the repo, and it cannot be otherwise.** Both data providers cap hourly history at roughly 60 days, so this covers weeks and one market regime. It is enough to see whether tighter stops get whipsawed; it is nowhere near enough to claim an edge. Re-run it periodically and look for a consistent answer rather than acting on one run.

## The trade-off

A tighter stop buys a bigger R on the same objective and buys more stop-outs. Which wins is the only question here. Both columns are the same signals, on the same bars, entered at the same trigger — the stop is the single difference.

|  | Signals | Trig% | Stopped | Obj% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Higher-timeframe stop | 689 | 61% | 25% | 63% | -0.02 | -0.014 | -9.32 |
| 60m refined stop | 689 | 61% | 49% | 44% | -0.25 | -0.150 | -103.16 |

Difference: **-0.136R per signal** — **the refined stop loses** — the extra whipsaw costs more than the better multiple buys.

## What refinement did

- **276** signals had their stop genuinely tightened, by a mean factor of **2.61×**.
- That moved the promised first objective from **0.79R** to **2.09R** on those signals.
- **144** triggered but were declined, so the higher-timeframe stop stood.
- **269** never triggered at all — identical under both by construction, and kept in the sample so the two columns describe the same population.

Why refinement declined:

- 83× — refined risk is under 20% of the original — too tight to be structure
- 21× — intraday structure sits wider than the higher-timeframe invalidation
- 4× — refined risk 0.2200 is under 0.15% of price — inside the noise
- 3× — refined risk 0.0300 is under 0.15% of price — inside the noise
- 2× — refined risk 0.1900 is under 0.15% of price — inside the noise
- 2× — refined risk 0.0650 is under 0.15% of price — inside the noise
- 2× — refined risk 0.0200 is under 0.15% of price — inside the noise
- 2× — refined risk 0.1000 is under 0.15% of price — inside the noise
- 2× — refined risk 0.0496 is under 0.15% of price — inside the noise
- 1× — refined risk 0.4500 is under 0.15% of price — inside the noise
- 1× — refined risk 0.2600 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0800 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0000 is under 0.15% of price — inside the noise
- 1× — refined risk 0.3900 is under 0.15% of price — inside the noise
- 1× — refined risk 0.2400 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0400 is under 0.15% of price — inside the noise
- 1× — refined risk 0.4670 is under 0.15% of price — inside the noise
- 1× — refined risk 0.5400 is under 0.15% of price — inside the noise
- 1× — refined risk 0.1100 is under 0.15% of price — inside the noise
- 1× — refined risk 0.6200 is under 0.15% of price — inside the noise
- 1× — refined risk 0.4000 is under 0.15% of price — inside the noise
- 1× — refined risk 0.3850 is under 0.15% of price — inside the noise
- 1× — refined risk 0.1600 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0700 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0600 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0450 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0350 is under 0.15% of price — inside the noise
- 1× — refined risk 0.2325 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0595 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0500 is under 0.15% of price — inside the noise
- 1× — refined risk 0.0900 is under 0.15% of price — inside the noise
- 1× — refined risk 0.1150 is under 0.15% of price — inside the noise

## By timeframe

Refinement should help most where the higher-timeframe bar is widest — a monthly stop is a long way from a 60-minute one.

|  | n | Base R/signal | Refined R/signal | Δ | Base Obj% | Refined Obj% |
| --- | --- | --- | --- | --- | --- | --- |
| D | 613 | -0.021 | -0.161 | -0.140 | 62% | 42% |
| W | 76 | +0.047 | -0.062 | -0.109 | 76% | 61% |

## By pattern

Compression setups already have tight risk and have the least to gain.

|  | n | Base R/signal | Refined R/signal | Δ | Base Obj% | Refined Obj% |
| --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 367 | +0.008 | -0.090 | -0.098 | 48% | 33% |
| 2-2 Reversal | 99 | -0.067 | -0.325 | -0.257 | 81% | 54% |
| 2-1-2 Continuation | 69 | -0.066 | -0.252 | -0.187 | 80% | 51% |
| 2-1-2 Reversal | 55 | +0.030 | -0.142 | -0.173 | 90% | 65% |
| 3-2 Continuation | 29 | -0.271 | -0.406 | -0.134 | 0% | 0% |
| 3-1-2 Reversal | 26 | +0.045 | -0.139 | -0.184 | 94% | 65% |
| Rev Strat (1-2-2) Reversal | 19 | +0.012 | -0.100 | -0.112 | 90% | 70% |
| 3-2-2 Reversal | 16 | +0.228 | +0.203 | -0.025 | 92% | 83% |
| 1-1-2 Continuation | 9 | +0.015 | +0.136 | +0.122 | 67% | 67% |

---

_60m never selects: the setup, direction, trigger and both targets come from the higher timeframe untouched, and refinement only moves the stop. It only ever tightens — intraday structure wider than the higher-timeframe invalidation is declined — and refuses stops inside the noise. Both variants are resolved on hourly bars, because a stop this tight is hit intraday and daily bars would systematically under-report the whipsaw that is the whole cost being measured._
