# Edge Report — live signal record

_Generated 2026-12-25_ · **2720** settled signals from 2026-08-17 to 2026-12-25 · 47 open, 33 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1879 of 2720) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.59R per trade taken**, +1.10R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.59R**.
- Trades ran **2.29R** in favour at best and **0.64R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1278 | 65% | 834 | 80% | +1.52 | +0.99 | +1263.63 |
| 55–64 | 1125 | 71% | 798 | 69% | +2.15 | +1.52 | +1714.78 |
| 65–74 (High) | 285 | 78% | 221 | 62% | +0.04 | +0.03 | +9.76 |
| 75+ (High) | 32 | 81% | 26 | 62% | +0.19 | +0.16 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.002** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 824 | +2.31 | 1896 | +0.57 | +1.74 | 75% vs 72% |
| `ftfc-aligned` | 582 | +2.23 | 2138 | +0.79 | +1.44 | 70% vs 74% |
| `ftfc-opposed` | 582 | +2.23 | 2138 | +0.79 | +1.44 | 70% vs 74% |
| `base` | 2720 | +1.10 | 0 | +0.00 | +1.10 | 73% vs 0% |
| `rr-poor` | 1889 | +1.28 | 831 | +0.70 | +0.57 | 84% vs 39% |
| `reversal-backed` | 1511 | +1.20 | 1209 | +0.97 | +0.23 | 77% vs 67% |
| `close-location` | 1474 | +1.16 | 1246 | +1.02 | +0.14 | 75% vs 70% |
| `rr-ok` | 765 | +0.76 | 1955 | +1.24 | -0.48 | 40% vs 82% |
| `rr-strong` | 66 | +0.07 | 2654 | +1.13 | -1.06 | 35% vs 74% |
| `volume` | 604 | +0.03 | 2116 | +1.41 | -1.38 | 67% vs 74% |
| `ftfc-full` | 2136 | +0.79 | 584 | +2.22 | -1.43 | 74% vs 70% |
| `in-force` | 1293 | -0.04 | 1427 | +2.13 | -2.17 | 75% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 721 | 74% | 531 | 78% | -0.05 | -0.04 | -25.49 |
| 2-2 Continuation | 720 | 68% | 487 | 64% | +1.19 | +0.80 | +577.49 |
| 2-1-2 Reversal | 325 | 69% | 223 | 70% | -0.05 | -0.03 | -10.94 |
| 2-1-2 Continuation | 297 | 72% | 213 | 77% | +2.84 | +2.04 | +604.72 |
| Rev Strat (1-2-2) Reversal | 195 | 57% | 112 | 83% | +0.03 | +0.01 | +2.84 |
| 3-2-2 Reversal | 138 | 59% | 81 | 81% | +6.69 | +3.93 | +541.98 |
| 3-1-2 Reversal | 134 | 65% | 87 | 83% | +15.04 | +9.76 | +1308.05 |
| 3-2 Continuation | 122 | 85% | 104 | 65% | -0.08 | -0.07 | -8.17 |
| 1-1-2 Continuation | 68 | 60% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1678 | 66% | 1102 | 73% | -0.03 | -0.02 | -28.27 |
| W | 769 | 72% | 552 | 76% | +1.01 | +0.72 | +555.53 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2136 | 67% | 1422 | 74% | +1.19 | +0.79 | +1694.02 |
| Mixed | 582 | 79% | 457 | 70% | +2.84 | +2.23 | +1299.19 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1207 | 70% | 845 | 67% | +1.39 | +0.97 | +1176.77 |
| Reversal | 1513 | 68% | 1034 | 77% | +1.76 | +1.20 | +1816.45 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1896 | 69% | 1315 | 72% | +0.83 | +0.57 | +1088.65 |
| Inside-bar compression (X-1-?) | 824 | 68% | 564 | 75% | +3.38 | +2.31 | +1904.57 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 117 | 17% | 20 | 100% | +151.84 | +25.96 | +3036.74 |
| TLT | 73 | 67% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 81 | 80% | 65 | 82% | +0.26 | +0.21 | +16.72 |
| BTC-USD | 64 | 80% | 51 | 75% | +0.15 | +0.12 | +7.76 |
| LTC-USD | 60 | 77% | 46 | 78% | +0.13 | +0.10 | +6.19 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 67 | 75% | 50 | 66% | +0.07 | +0.05 | +3.60 |
| SOL-USD | 66 | 73% | 48 | 73% | +0.07 | +0.05 | +3.48 |
| EURUSD=X | 86 | 9% | 8 | 50% | +0.50 | +0.05 | +4.00 |
| ETH-USD | 69 | 78% | 54 | 70% | +0.03 | +0.02 | +1.45 |
| XLI | 89 | 75% | 67 | 85% | +0.03 | +0.02 | +1.84 |
| XLU | 90 | 74% | 67 | 70% | +0.02 | +0.02 | +1.51 |
| DIA | 88 | 84% | 74 | 81% | +0.02 | +0.01 | +1.28 |
| META | 80 | 63% | 50 | 70% | +0.01 | +0.01 | +0.41 |
| HYPE-USD | 57 | 82% | 47 | 68% | -0.00 | -0.00 | -0.06 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| AMZN | 75 | 80% | 60 | 82% | -0.02 | -0.01 | -1.11 |
| SMH | 83 | 71% | 59 | 76% | -0.02 | -0.02 | -1.44 |
| XLK | 84 | 73% | 61 | 72% | -0.05 | -0.04 | -3.00 |
| MSFT | 77 | 77% | 59 | 76% | -0.05 | -0.04 | -2.79 |
| NVDA | 87 | 64% | 56 | 70% | -0.06 | -0.04 | -3.43 |
| QQQ | 83 | 78% | 65 | 66% | -0.05 | -0.04 | -3.57 |
| GC=F | 82 | 62% | 51 | 75% | -0.08 | -0.05 | -3.90 |
| XLE | 91 | 71% | 65 | 68% | -0.07 | -0.05 | -4.39 |
| IWM | 83 | 67% | 56 | 73% | -0.07 | -0.05 | -4.14 |
| XLV | 85 | 73% | 62 | 68% | -0.07 | -0.05 | -4.60 |
| SPY | 72 | 75% | 54 | 69% | -0.09 | -0.07 | -5.00 |
| XLF | 92 | 77% | 71 | 69% | -0.10 | -0.08 | -7.02 |
| XLC | 77 | 77% | 59 | 76% | -0.10 | -0.08 | -5.94 |
| XLY | 74 | 76% | 56 | 77% | -0.11 | -0.08 | -5.93 |
| AAPL | 84 | 71% | 60 | 67% | -0.17 | -0.12 | -10.47 |
| GLD | 88 | 68% | 60 | 68% | -0.23 | -0.16 | -13.77 |
| TSLA | 74 | 72% | 53 | 70% | -0.24 | -0.17 | -12.94 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
