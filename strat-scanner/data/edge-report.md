# Edge Report — live signal record

_Generated 2026-12-24_ · **2697** settled signals from 2026-08-17 to 2026-12-24 · 42 open, 35 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1860 of 2697) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.61R per trade taken**, +1.11R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.61R**.
- Trades ran **2.31R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1267 | 65% | 825 | 80% | +1.53 | +1.00 | +1264.07 |
| 55–64 | 1114 | 71% | 789 | 69% | +2.17 | +1.54 | +1714.52 |
| 65–74 (High) | 284 | 77% | 220 | 62% | +0.04 | +0.03 | +9.71 |
| 75+ (High) | 32 | 81% | 26 | 62% | +0.19 | +0.16 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.000** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 820 | +2.32 | 1877 | +0.58 | +1.74 | 75% vs 72% |
| `ftfc-aligned` | 576 | +2.26 | 2121 | +0.80 | +1.46 | 70% vs 74% |
| `ftfc-opposed` | 576 | +2.26 | 2121 | +0.80 | +1.46 | 70% vs 74% |
| `base` | 2697 | +1.11 | 0 | +0.00 | +1.11 | 73% vs 0% |
| `rr-poor` | 1870 | +1.29 | 827 | +0.71 | +0.58 | 84% vs 39% |
| `reversal-backed` | 1498 | +1.21 | 1199 | +0.98 | +0.23 | 77% vs 67% |
| `close-location` | 1455 | +1.18 | 1242 | +1.03 | +0.15 | 75% vs 70% |
| `rr-ok` | 761 | +0.76 | 1936 | +1.25 | -0.49 | 40% vs 82% |
| `rr-strong` | 66 | +0.07 | 2631 | +1.14 | -1.07 | 35% vs 74% |
| `volume` | 603 | +0.03 | 2094 | +1.42 | -1.40 | 67% vs 74% |
| `ftfc-full` | 2119 | +0.80 | 578 | +2.25 | -1.45 | 74% vs 70% |
| `in-force` | 1277 | -0.04 | 1420 | +2.14 | -2.18 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 713 | 67% | 480 | 63% | +1.20 | +0.81 | +575.87 |
| 2-2 Reversal | 713 | 73% | 524 | 78% | -0.05 | -0.03 | -24.32 |
| 2-1-2 Reversal | 325 | 69% | 223 | 70% | -0.05 | -0.03 | -10.94 |
| 2-1-2 Continuation | 295 | 72% | 211 | 77% | +2.86 | +2.05 | +604.41 |
| Rev Strat (1-2-2) Reversal | 193 | 58% | 112 | 83% | +0.03 | +0.01 | +2.84 |
| 3-2-2 Reversal | 137 | 58% | 80 | 83% | +6.79 | +3.96 | +542.98 |
| 3-1-2 Reversal | 132 | 65% | 86 | 83% | +15.21 | +9.91 | +1307.99 |
| 3-2 Continuation | 121 | 85% | 103 | 65% | -0.08 | -0.07 | -8.22 |
| 1-1-2 Continuation | 68 | 60% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1659 | 65% | 1086 | 72% | -0.03 | -0.02 | -29.99 |
| W | 765 | 72% | 549 | 76% | +1.02 | +0.73 | +557.38 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2119 | 66% | 1407 | 74% | +1.20 | +0.80 | +1691.15 |
| Mixed | 576 | 79% | 453 | 70% | +2.87 | +2.26 | +1302.19 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1197 | 70% | 835 | 67% | +1.41 | +0.98 | +1174.79 |
| Reversal | 1500 | 68% | 1025 | 77% | +1.77 | +1.21 | +1818.55 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1877 | 69% | 1299 | 72% | +0.84 | +0.58 | +1089.15 |
| Inside-bar compression (X-1-?) | 820 | 68% | 561 | 75% | +3.39 | +2.32 | +1904.19 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 117 | 17% | 20 | 100% | +151.84 | +25.96 | +3036.74 |
| TLT | 73 | 67% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 81 | 80% | 65 | 82% | +0.26 | +0.21 | +16.72 |
| BTC-USD | 64 | 80% | 51 | 75% | +0.15 | +0.12 | +7.76 |
| LTC-USD | 59 | 78% | 46 | 78% | +0.13 | +0.10 | +6.19 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 67 | 75% | 50 | 66% | +0.07 | +0.05 | +3.60 |
| SOL-USD | 66 | 73% | 48 | 73% | +0.07 | +0.05 | +3.48 |
| EURUSD=X | 85 | 9% | 8 | 50% | +0.50 | +0.05 | +4.00 |
| ETH-USD | 69 | 78% | 54 | 70% | +0.03 | +0.02 | +1.45 |
| XLI | 88 | 75% | 66 | 85% | +0.03 | +0.02 | +1.84 |
| XLU | 89 | 74% | 66 | 70% | +0.02 | +0.01 | +1.24 |
| DIA | 87 | 84% | 73 | 81% | +0.01 | +0.01 | +1.05 |
| META | 80 | 63% | 50 | 70% | +0.01 | +0.01 | +0.41 |
| XLP | 81 | 72% | 58 | 71% | -0.00 | -0.00 | -0.16 |
| HYPE-USD | 56 | 82% | 46 | 67% | -0.00 | -0.00 | -0.11 |
| SMH | 83 | 71% | 59 | 76% | -0.02 | -0.02 | -1.44 |
| MSFT | 74 | 76% | 56 | 77% | -0.03 | -0.03 | -1.94 |
| AMZN | 74 | 80% | 59 | 81% | -0.04 | -0.03 | -2.22 |
| QQQ | 81 | 78% | 63 | 67% | -0.04 | -0.03 | -2.57 |
| XLK | 84 | 73% | 61 | 72% | -0.05 | -0.04 | -3.00 |
| NVDA | 86 | 64% | 55 | 69% | -0.06 | -0.04 | -3.48 |
| GC=F | 81 | 63% | 51 | 75% | -0.08 | -0.05 | -3.90 |
| XLE | 90 | 71% | 64 | 67% | -0.07 | -0.05 | -4.44 |
| IWM | 82 | 67% | 55 | 73% | -0.08 | -0.05 | -4.14 |
| XLV | 84 | 73% | 61 | 67% | -0.08 | -0.06 | -4.83 |
| SPY | 71 | 75% | 53 | 68% | -0.09 | -0.07 | -5.00 |
| XLC | 77 | 77% | 59 | 76% | -0.10 | -0.08 | -5.94 |
| XLF | 91 | 78% | 71 | 69% | -0.10 | -0.08 | -7.02 |
| XLY | 74 | 76% | 56 | 77% | -0.11 | -0.08 | -5.93 |
| AAPL | 82 | 71% | 58 | 67% | -0.17 | -0.12 | -10.11 |
| GLD | 88 | 68% | 60 | 68% | -0.23 | -0.16 | -13.77 |
| TSLA | 74 | 72% | 53 | 70% | -0.24 | -0.17 | -12.94 |
| GOOGL | 78 | 81% | 63 | 62% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
