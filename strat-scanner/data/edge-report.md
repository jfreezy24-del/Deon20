# Edge Report — live signal record

_Generated 2026-11-30_ · **2188** settled signals from 2026-08-17 to 2026-11-29 · 36 open, 32 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1492 of 2188) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +2.03R per trade taken**, +1.38R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+2.03R**.
- Trades ran **2.74R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1022 | 64% | 652 | 81% | +1.95 | +1.25 | +1273.50 |
| 55–64 | 916 | 71% | 647 | 69% | +2.68 | +1.89 | +1730.75 |
| 65–74 (High) | 225 | 76% | 172 | 63% | +0.07 | +0.06 | +12.74 |
| 75+ (High) | 25 | 84% | 21 | 67% | +0.31 | +0.26 | +6.47 |

Spearman rank correlation between confidence and realised R: **0.012** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 659 | +2.91 | 1529 | +0.72 | +2.18 | 76% vs 72% |
| `ftfc-aligned` | 468 | +2.80 | 1720 | +1.00 | +1.80 | 72% vs 74% |
| `ftfc-opposed` | 468 | +2.80 | 1720 | +1.00 | +1.80 | 72% vs 74% |
| `base` | 2188 | +1.38 | 0 | +0.00 | +1.38 | 73% vs 0% |
| `rr-poor` | 1504 | +1.61 | 684 | +0.88 | +0.73 | 84% vs 41% |
| `reversal-backed` | 1214 | +1.50 | 974 | +1.23 | +0.27 | 78% vs 68% |
| `close-location` | 1154 | +1.51 | 1034 | +1.24 | +0.26 | 75% vs 70% |
| `rr-ok` | 634 | +0.93 | 1554 | +1.57 | -0.64 | 41% vs 83% |
| `rr-strong` | 50 | +0.32 | 2138 | +1.41 | -1.09 | 45% vs 74% |
| `volume` | 511 | +0.03 | 1677 | +1.79 | -1.76 | 67% vs 75% |
| `ftfc-full` | 1718 | +1.00 | 470 | +2.79 | -1.79 | 74% vs 72% |
| `in-force` | 1020 | -0.02 | 1168 | +2.60 | -2.62 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 581 | 72% | 419 | 78% | -0.05 | -0.04 | -22.59 |
| 2-2 Continuation | 579 | 65% | 377 | 62% | +1.55 | +1.01 | +584.81 |
| 2-1-2 Reversal | 260 | 68% | 177 | 71% | -0.02 | -0.01 | -3.47 |
| 2-1-2 Continuation | 239 | 72% | 173 | 79% | +3.51 | +2.54 | +607.28 |
| Rev Strat (1-2-2) Reversal | 161 | 57% | 92 | 83% | +0.01 | +0.01 | +1.02 |
| 3-1-2 Reversal | 109 | 64% | 70 | 84% | +18.70 | +12.01 | +1309.08 |
| 3-2-2 Reversal | 105 | 62% | 65 | 82% | +8.33 | +5.16 | +541.58 |
| 3-2 Continuation | 103 | 83% | 86 | 72% | +0.04 | +0.03 | +3.15 |
| 1-1-2 Continuation | 51 | 65% | 33 | 67% | +0.08 | +0.05 | +2.60 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1378 | 65% | 889 | 72% | -0.02 | -0.01 | -14.52 |
| W | 599 | 71% | 428 | 76% | +1.32 | +0.94 | +563.51 |
| M | 211 | 83% | 175 | 70% | +14.14 | +11.73 | +2474.47 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1718 | 65% | 1125 | 74% | +1.52 | +1.00 | +1714.19 |
| Mixed | 468 | 78% | 367 | 72% | +3.57 | +2.80 | +1309.27 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 972 | 69% | 669 | 68% | +1.79 | +1.23 | +1197.83 |
| Reversal | 1216 | 68% | 823 | 78% | +2.22 | +1.50 | +1825.63 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1529 | 68% | 1039 | 72% | +1.07 | +0.72 | +1107.98 |
| Inside-bar compression (X-1-?) | 659 | 69% | 453 | 76% | +4.23 | +2.91 | +1915.48 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 91 | 18% | 16 | 100% | +189.76 | +33.36 | +3036.15 |
| AMD | 67 | 78% | 52 | 85% | +0.36 | +0.28 | +18.71 |
| TLT | 63 | 67% | 42 | 79% | +0.32 | +0.21 | +13.42 |
| LTC-USD | 47 | 81% | 38 | 84% | +0.19 | +0.15 | +7.11 |
| BTC-USD | 52 | 83% | 43 | 77% | +0.17 | +0.14 | +7.52 |
| SOL-USD | 58 | 74% | 43 | 74% | +0.12 | +0.09 | +4.96 |
| XRP-USD | 66 | 64% | 42 | 71% | +0.11 | +0.07 | +4.80 |
| XLK | 65 | 66% | 43 | 79% | +0.10 | +0.06 | +4.11 |
| ETH-USD | 56 | 77% | 43 | 72% | +0.07 | +0.05 | +3.02 |
| HYPE-USD | 45 | 80% | 36 | 67% | +0.06 | +0.05 | +2.32 |
| META | 69 | 62% | 43 | 74% | +0.05 | +0.03 | +2.20 |
| DIA | 72 | 83% | 60 | 82% | +0.03 | +0.02 | +1.79 |
| XLU | 72 | 71% | 51 | 67% | +0.03 | +0.02 | +1.74 |
| EURUSD=X | 65 | 8% | 5 | 60% | +0.28 | +0.02 | +1.40 |
| QQQ | 62 | 74% | 46 | 67% | +0.02 | +0.02 | +1.03 |
| SMH | 63 | 67% | 42 | 76% | +0.02 | +0.01 | +0.68 |
| DOGE-USD | 59 | 73% | 43 | 63% | +0.01 | +0.01 | +0.53 |
| NVDA | 70 | 61% | 43 | 72% | +0.00 | +0.00 | +0.12 |
| XLI | 69 | 71% | 49 | 84% | -0.01 | -0.01 | -0.41 |
| GC=F | 69 | 62% | 43 | 79% | -0.01 | -0.01 | -0.56 |
| AMZN | 62 | 79% | 49 | 82% | -0.02 | -0.02 | -1.07 |
| MSFT | 58 | 78% | 45 | 78% | -0.05 | -0.04 | -2.47 |
| XLC | 63 | 79% | 50 | 80% | -0.06 | -0.05 | -3.19 |
| SPY | 54 | 72% | 39 | 69% | -0.08 | -0.05 | -2.94 |
| XLP | 67 | 67% | 45 | 67% | -0.08 | -0.05 | -3.67 |
| IWM | 72 | 65% | 47 | 70% | -0.09 | -0.06 | -4.17 |
| XLV | 70 | 71% | 50 | 66% | -0.11 | -0.08 | -5.56 |
| XLF | 75 | 79% | 59 | 66% | -0.12 | -0.09 | -6.98 |
| AAPL | 61 | 72% | 44 | 70% | -0.15 | -0.11 | -6.60 |
| XLE | 71 | 75% | 53 | 62% | -0.15 | -0.11 | -7.78 |
| XLY | 62 | 77% | 48 | 75% | -0.14 | -0.11 | -6.85 |
| GLD | 75 | 67% | 50 | 72% | -0.17 | -0.11 | -8.54 |
| TSLA | 57 | 72% | 41 | 73% | -0.17 | -0.12 | -7.12 |
| GOOGL | 61 | 80% | 49 | 55% | -0.41 | -0.33 | -20.23 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
