# Edge Report — live signal record

_Generated 2026-12-30_ · **2768** settled signals from 2026-08-17 to 2026-12-30 · 40 open, 50 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1908 of 2768) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 5% timed out.
- **Expectancy +1.57R per trade taken**, +1.08R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.57R**.
- Trades ran **2.26R** in favour at best and **0.64R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1302 | 65% | 849 | 80% | +1.49 | +0.97 | +1262.25 |
| 55–64 | 1143 | 71% | 808 | 69% | +2.12 | +1.50 | +1714.74 |
| 65–74 (High) | 290 | 78% | 225 | 61% | +0.05 | +0.04 | +10.47 |
| 75+ (High) | 33 | 79% | 26 | 62% | +0.19 | +0.15 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.003** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 834 | +2.28 | 1934 | +0.56 | +1.72 | 74% vs 72% |
| `ftfc-aligned` | 592 | +2.19 | 2176 | +0.78 | +1.41 | 70% vs 74% |
| `ftfc-opposed` | 592 | +2.19 | 2176 | +0.78 | +1.41 | 70% vs 74% |
| `base` | 2768 | +1.08 | 0 | +0.00 | +1.08 | 73% vs 0% |
| `rr-poor` | 1917 | +1.26 | 851 | +0.68 | +0.57 | 84% vs 39% |
| `reversal-backed` | 1539 | +1.18 | 1229 | +0.96 | +0.22 | 77% vs 67% |
| `close-location` | 1502 | +1.14 | 1266 | +1.01 | +0.14 | 75% vs 69% |
| `rr-ok` | 784 | +0.74 | 1984 | +1.22 | -0.48 | 39% vs 82% |
| `rr-strong` | 67 | +0.04 | 2701 | +1.11 | -1.06 | 35% vs 74% |
| `volume` | 607 | +0.03 | 2161 | +1.38 | -1.35 | 67% vs 74% |
| `ftfc-full` | 2174 | +0.78 | 594 | +2.18 | -1.40 | 74% vs 70% |
| `in-force` | 1316 | -0.03 | 1452 | +2.09 | -2.13 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 735 | 73% | 540 | 78% | -0.05 | -0.04 | -26.87 |
| 2-2 Continuation | 730 | 68% | 493 | 63% | +1.17 | +0.79 | +578.29 |
| 2-1-2 Reversal | 327 | 69% | 224 | 70% | -0.05 | -0.03 | -10.19 |
| 2-1-2 Continuation | 303 | 72% | 217 | 77% | +2.78 | +1.99 | +603.82 |
| Rev Strat (1-2-2) Reversal | 204 | 57% | 116 | 83% | +0.04 | +0.02 | +4.42 |
| 3-2-2 Reversal | 139 | 58% | 81 | 81% | +6.69 | +3.90 | +541.98 |
| 3-1-2 Reversal | 136 | 65% | 89 | 81% | +14.67 | +9.60 | +1306.05 |
| 3-2 Continuation | 126 | 85% | 107 | 64% | -0.07 | -0.06 | -7.72 |
| 1-1-2 Continuation | 68 | 60% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1711 | 65% | 1120 | 73% | -0.03 | -0.02 | -29.58 |
| W | 784 | 72% | 563 | 75% | +0.99 | +0.71 | +556.12 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2174 | 66% | 1441 | 74% | +1.18 | +0.78 | +1695.62 |
| Mixed | 592 | 79% | 467 | 70% | +2.78 | +2.19 | +1296.89 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1227 | 70% | 858 | 67% | +1.37 | +0.96 | +1177.11 |
| Reversal | 1541 | 68% | 1050 | 77% | +1.73 | +1.18 | +1815.39 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1934 | 69% | 1337 | 72% | +0.82 | +0.56 | +1090.09 |
| Inside-bar compression (X-1-?) | 834 | 68% | 571 | 74% | +3.33 | +2.28 | +1902.41 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 122 | 17% | 21 | 100% | +144.61 | +24.89 | +3036.89 |
| TLT | 74 | 66% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 83 | 80% | 66 | 80% | +0.26 | +0.20 | +16.98 |
| BTC-USD | 66 | 80% | 53 | 75% | +0.15 | +0.12 | +7.96 |
| LTC-USD | 62 | 77% | 48 | 77% | +0.11 | +0.08 | +5.26 |
| EURUSD=X | 90 | 11% | 10 | 40% | +0.55 | +0.06 | +5.49 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 71 | 76% | 54 | 67% | +0.07 | +0.05 | +3.66 |
| SOL-USD | 68 | 74% | 50 | 72% | +0.05 | +0.04 | +2.68 |
| ETH-USD | 70 | 79% | 55 | 71% | +0.03 | +0.02 | +1.70 |
| XLI | 89 | 75% | 67 | 85% | +0.03 | +0.02 | +1.84 |
| XLU | 90 | 74% | 67 | 70% | +0.02 | +0.02 | +1.51 |
| DIA | 89 | 84% | 75 | 81% | +0.02 | +0.01 | +1.29 |
| HYPE-USD | 59 | 81% | 48 | 69% | -0.00 | -0.00 | -0.01 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| META | 81 | 63% | 51 | 69% | -0.01 | -0.01 | -0.59 |
| AMZN | 77 | 79% | 61 | 80% | -0.01 | -0.01 | -0.81 |
| SMH | 84 | 70% | 59 | 76% | -0.02 | -0.02 | -1.44 |
| XLK | 84 | 73% | 61 | 72% | -0.05 | -0.04 | -3.00 |
| GC=F | 84 | 63% | 53 | 74% | -0.06 | -0.04 | -3.05 |
| NVDA | 88 | 64% | 56 | 70% | -0.06 | -0.04 | -3.43 |
| XLE | 93 | 72% | 67 | 69% | -0.05 | -0.04 | -3.67 |
| QQQ | 84 | 77% | 65 | 66% | -0.05 | -0.04 | -3.57 |
| MSFT | 78 | 77% | 60 | 75% | -0.06 | -0.05 | -3.79 |
| IWM | 83 | 67% | 56 | 73% | -0.07 | -0.05 | -4.14 |
| XLV | 87 | 72% | 63 | 67% | -0.09 | -0.06 | -5.60 |
| XLC | 79 | 76% | 60 | 77% | -0.09 | -0.07 | -5.20 |
| SPY | 72 | 75% | 54 | 69% | -0.09 | -0.07 | -5.00 |
| XLF | 92 | 77% | 71 | 69% | -0.10 | -0.08 | -7.02 |
| XLY | 76 | 74% | 56 | 77% | -0.11 | -0.08 | -5.93 |
| AAPL | 86 | 71% | 61 | 67% | -0.17 | -0.12 | -10.46 |
| GLD | 90 | 69% | 62 | 66% | -0.24 | -0.16 | -14.84 |
| TSLA | 75 | 71% | 53 | 70% | -0.24 | -0.17 | -12.94 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
