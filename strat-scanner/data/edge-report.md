# Edge Report — live signal record

_Generated 2026-12-10_ · **2374** settled signals from 2026-08-17 to 2026-12-10 · 60 open, 50 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1635 of 2374) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.84R per trade taken**, +1.27R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.84R**.
- Trades ran **2.55R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1103 | 65% | 713 | 81% | +1.78 | +1.15 | +1270.54 |
| 55–64 | 993 | 71% | 706 | 69% | +2.45 | +1.74 | +1729.65 |
| 65–74 (High) | 248 | 77% | 191 | 62% | +0.04 | +0.03 | +7.23 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.006** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 729 | +2.63 | 1645 | +0.67 | +1.96 | 76% vs 72% |
| `ftfc-aligned` | 504 | +2.60 | 1870 | +0.91 | +1.69 | 72% vs 74% |
| `ftfc-opposed` | 504 | +2.60 | 1870 | +0.91 | +1.69 | 72% vs 74% |
| `base` | 2374 | +1.27 | 0 | +0.00 | +1.27 | 73% vs 0% |
| `rr-poor` | 1635 | +1.48 | 739 | +0.80 | +0.68 | 84% vs 40% |
| `reversal-backed` | 1318 | +1.38 | 1056 | +1.13 | +0.26 | 78% vs 67% |
| `close-location` | 1258 | +1.37 | 1116 | +1.15 | +0.22 | 75% vs 71% |
| `rr-ok` | 679 | +0.86 | 1695 | +1.43 | -0.57 | 40% vs 82% |
| `rr-strong` | 60 | +0.17 | 2314 | +1.30 | -1.13 | 39% vs 74% |
| `volume` | 535 | +0.03 | 1839 | +1.63 | -1.60 | 67% vs 75% |
| `ftfc-full` | 1868 | +0.91 | 506 | +2.59 | -1.67 | 74% vs 72% |
| `in-force` | 1113 | -0.02 | 1261 | +2.41 | -2.43 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 626 | 73% | 456 | 78% | -0.05 | -0.04 | -23.05 |
| 2-2 Continuation | 619 | 66% | 409 | 61% | +1.41 | +0.93 | +578.41 |
| 2-1-2 Reversal | 284 | 69% | 195 | 71% | -0.03 | -0.02 | -4.88 |
| 2-1-2 Continuation | 263 | 73% | 191 | 79% | +3.18 | +2.31 | +608.02 |
| Rev Strat (1-2-2) Reversal | 177 | 59% | 104 | 84% | +0.02 | +0.01 | +2.17 |
| 3-1-2 Reversal | 120 | 66% | 79 | 84% | +16.57 | +10.91 | +1309.05 |
| 3-2-2 Reversal | 113 | 62% | 70 | 83% | +7.74 | +4.80 | +542.03 |
| 3-2 Continuation | 110 | 84% | 92 | 70% | -0.01 | -0.01 | -0.68 |
| 1-1-2 Continuation | 62 | 63% | 39 | 69% | +0.06 | +0.04 | +2.40 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1469 | 65% | 957 | 73% | -0.02 | -0.01 | -17.17 |
| W | 661 | 72% | 475 | 76% | +1.18 | +0.85 | +560.07 |
| M | 244 | 83% | 203 | 69% | +12.17 | +10.13 | +2470.58 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1868 | 66% | 1238 | 74% | +1.38 | +0.91 | +1704.76 |
| Mixed | 504 | 79% | 397 | 72% | +3.30 | +2.60 | +1308.72 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1054 | 69% | 731 | 67% | +1.63 | +1.13 | +1188.15 |
| Reversal | 1320 | 68% | 904 | 78% | +2.02 | +1.38 | +1825.33 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1645 | 69% | 1131 | 72% | +0.97 | +0.67 | +1098.88 |
| Inside-bar compression (X-1-?) | 729 | 69% | 504 | 76% | +3.80 | +2.63 | +1914.59 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 103 | 18% | 19 | 100% | +159.82 | +29.48 | +3036.65 |
| AMD | 72 | 79% | 57 | 82% | +0.33 | +0.26 | +18.56 |
| TLT | 65 | 66% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| BTC-USD | 57 | 82% | 47 | 77% | +0.17 | +0.14 | +8.10 |
| LTC-USD | 50 | 80% | 40 | 83% | +0.15 | +0.12 | +6.16 |
| SOL-USD | 61 | 74% | 45 | 76% | +0.12 | +0.09 | +5.24 |
| XRP-USD | 72 | 64% | 46 | 72% | +0.12 | +0.08 | +5.53 |
| ETH-USD | 61 | 77% | 47 | 72% | +0.07 | +0.05 | +3.21 |
| DOGE-USD | 63 | 75% | 47 | 64% | +0.07 | +0.05 | +3.15 |
| XLK | 71 | 68% | 48 | 77% | +0.06 | +0.04 | +2.68 |
| HYPE-USD | 51 | 82% | 42 | 69% | +0.04 | +0.04 | +1.85 |
| EURUSD=X | 72 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 68 | 68% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| META | 72 | 64% | 46 | 74% | +0.04 | +0.02 | +1.61 |
| XLU | 77 | 73% | 56 | 66% | +0.01 | +0.01 | +0.70 |
| NVDA | 76 | 62% | 47 | 74% | +0.01 | +0.01 | +0.66 |
| DIA | 80 | 84% | 67 | 79% | -0.00 | -0.00 | -0.31 |
| XLI | 78 | 74% | 58 | 83% | -0.01 | -0.01 | -0.58 |
| MSFT | 64 | 78% | 50 | 80% | -0.01 | -0.01 | -0.58 |
| AMZN | 65 | 80% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| QQQ | 69 | 77% | 53 | 66% | -0.02 | -0.02 | -1.06 |
| XLP | 72 | 69% | 50 | 68% | -0.04 | -0.03 | -2.13 |
| GC=F | 73 | 63% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| XLV | 76 | 72% | 55 | 69% | -0.06 | -0.04 | -3.38 |
| IWM | 76 | 66% | 50 | 70% | -0.09 | -0.06 | -4.62 |
| XLC | 67 | 79% | 53 | 75% | -0.11 | -0.09 | -5.85 |
| SPY | 58 | 74% | 43 | 65% | -0.13 | -0.09 | -5.49 |
| XLF | 79 | 80% | 63 | 67% | -0.12 | -0.10 | -7.56 |
| XLY | 66 | 79% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| AAPL | 67 | 70% | 47 | 70% | -0.14 | -0.10 | -6.66 |
| XLE | 75 | 72% | 54 | 63% | -0.14 | -0.10 | -7.78 |
| GLD | 83 | 66% | 55 | 69% | -0.22 | -0.14 | -11.99 |
| TSLA | 66 | 74% | 49 | 71% | -0.23 | -0.17 | -11.09 |
| GOOGL | 69 | 81% | 56 | 59% | -0.36 | -0.29 | -20.14 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
