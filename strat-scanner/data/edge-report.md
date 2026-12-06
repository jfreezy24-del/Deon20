# Edge Report — live signal record

_Generated 2026-12-06_ · **2297** settled signals from 2026-08-17 to 2026-12-05 · 52 open, 59 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1582 of 2297) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.91R per trade taken**, +1.32R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.91R**.
- Trades ran **2.61R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1072 | 64% | 691 | 81% | +1.84 | +1.19 | +1273.72 |
| 55–64 | 959 | 71% | 683 | 69% | +2.53 | +1.80 | +1730.62 |
| 65–74 (High) | 238 | 77% | 184 | 63% | +0.05 | +0.04 | +9.88 |
| 75+ (High) | 28 | 86% | 24 | 67% | +0.29 | +0.25 | +7.06 |

Spearman rank correlation between confidence and realised R: **0.007** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 703 | +2.73 | 1594 | +0.69 | +2.03 | 76% vs 72% |
| `ftfc-aligned` | 491 | +2.67 | 1806 | +0.95 | +1.72 | 72% vs 74% |
| `ftfc-opposed` | 491 | +2.67 | 1806 | +0.95 | +1.72 | 72% vs 74% |
| `base` | 2297 | +1.32 | 0 | +0.00 | +1.32 | 73% vs 0% |
| `rr-poor` | 1583 | +1.53 | 714 | +0.84 | +0.69 | 84% vs 41% |
| `reversal-backed` | 1268 | +1.44 | 1029 | +1.16 | +0.28 | 78% vs 68% |
| `close-location` | 1211 | +1.43 | 1086 | +1.19 | +0.24 | 75% vs 71% |
| `rr-ok` | 659 | +0.89 | 1638 | +1.49 | -0.59 | 41% vs 83% |
| `rr-strong` | 55 | +0.24 | 2242 | +1.34 | -1.11 | 42% vs 74% |
| `volume` | 526 | +0.03 | 1771 | +1.70 | -1.67 | 67% vs 75% |
| `ftfc-full` | 1804 | +0.95 | 493 | +2.66 | -1.71 | 74% vs 72% |
| `in-force` | 1083 | -0.02 | 1214 | +2.51 | -2.53 | 75% vs 71% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 604 | 66% | 397 | 62% | +1.47 | +0.97 | +585.17 |
| 2-2 Reversal | 604 | 73% | 438 | 78% | -0.06 | -0.04 | -24.40 |
| 2-1-2 Reversal | 274 | 69% | 189 | 71% | -0.02 | -0.02 | -4.29 |
| 2-1-2 Continuation | 255 | 74% | 188 | 79% | +3.24 | +2.39 | +608.47 |
| Rev Strat (1-2-2) Reversal | 169 | 58% | 98 | 84% | +0.03 | +0.01 | +2.48 |
| 3-1-2 Reversal | 114 | 65% | 74 | 85% | +17.71 | +11.49 | +1310.32 |
| 3-2-2 Reversal | 109 | 62% | 68 | 82% | +7.97 | +4.97 | +541.97 |
| 3-2 Continuation | 108 | 84% | 91 | 69% | -0.01 | -0.01 | -0.85 |
| 1-1-2 Continuation | 60 | 65% | 39 | 69% | +0.06 | +0.04 | +2.40 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1427 | 65% | 930 | 73% | -0.02 | -0.01 | -15.94 |
| W | 639 | 72% | 461 | 76% | +1.22 | +0.88 | +562.70 |
| M | 231 | 83% | 191 | 70% | +12.96 | +10.71 | +2474.51 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1804 | 66% | 1194 | 74% | +1.43 | +0.95 | +1710.80 |
| Mixed | 491 | 79% | 388 | 72% | +3.38 | +2.67 | +1310.48 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1027 | 70% | 715 | 68% | +1.67 | +1.16 | +1195.19 |
| Reversal | 1270 | 68% | 867 | 78% | +2.11 | +1.44 | +1826.08 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1594 | 69% | 1092 | 72% | +1.01 | +0.69 | +1104.37 |
| Inside-bar compression (X-1-?) | 703 | 70% | 490 | 76% | +3.91 | +2.73 | +1916.90 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 98 | 18% | 18 | 100% | +168.70 | +30.99 | +3036.60 |
| AMD | 70 | 79% | 55 | 85% | +0.38 | +0.30 | +20.92 |
| TLT | 64 | 67% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| LTC-USD | 48 | 81% | 39 | 85% | +0.18 | +0.15 | +7.16 |
| BTC-USD | 55 | 84% | 46 | 78% | +0.18 | +0.15 | +8.06 |
| XRP-USD | 70 | 64% | 45 | 73% | +0.15 | +0.09 | +6.53 |
| SOL-USD | 60 | 75% | 45 | 76% | +0.12 | +0.09 | +5.24 |
| ETH-USD | 59 | 78% | 46 | 74% | +0.07 | +0.06 | +3.38 |
| XLK | 70 | 67% | 47 | 77% | +0.05 | +0.04 | +2.54 |
| HYPE-USD | 50 | 82% | 41 | 68% | +0.04 | +0.04 | +1.77 |
| DOGE-USD | 62 | 74% | 46 | 63% | +0.05 | +0.03 | +2.15 |
| EURUSD=X | 71 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 67 | 69% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| XLU | 73 | 71% | 52 | 67% | +0.03 | +0.02 | +1.79 |
| META | 71 | 63% | 45 | 73% | +0.03 | +0.02 | +1.33 |
| NVDA | 74 | 64% | 47 | 74% | +0.01 | +0.01 | +0.66 |
| DIA | 75 | 84% | 63 | 79% | +0.00 | +0.00 | +0.05 |
| AMZN | 64 | 80% | 51 | 82% | -0.02 | -0.02 | -1.05 |
| XLI | 73 | 73% | 53 | 81% | -0.03 | -0.02 | -1.52 |
| QQQ | 67 | 76% | 51 | 65% | -0.03 | -0.02 | -1.42 |
| GC=F | 72 | 63% | 45 | 78% | -0.04 | -0.02 | -1.70 |
| XLP | 71 | 69% | 49 | 67% | -0.05 | -0.03 | -2.36 |
| MSFT | 62 | 77% | 48 | 79% | -0.05 | -0.04 | -2.18 |
| IWM | 72 | 65% | 47 | 70% | -0.09 | -0.06 | -4.17 |
| XLC | 64 | 80% | 51 | 78% | -0.08 | -0.07 | -4.19 |
| XLV | 75 | 72% | 54 | 69% | -0.09 | -0.07 | -5.09 |
| SPY | 55 | 73% | 40 | 68% | -0.10 | -0.07 | -3.99 |
| AAPL | 64 | 72% | 46 | 72% | -0.12 | -0.09 | -5.66 |
| XLF | 77 | 79% | 61 | 66% | -0.13 | -0.10 | -7.98 |
| XLE | 74 | 73% | 54 | 63% | -0.14 | -0.11 | -7.78 |
| XLY | 63 | 78% | 49 | 76% | -0.14 | -0.11 | -6.74 |
| TSLA | 61 | 74% | 45 | 73% | -0.17 | -0.12 | -7.47 |
| GLD | 79 | 68% | 54 | 70% | -0.20 | -0.14 | -10.99 |
| GOOGL | 67 | 81% | 54 | 57% | -0.39 | -0.31 | -21.06 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
