# Edge Report — live signal record

_Generated 2026-12-04_ · **2246** settled signals from 2026-08-17 to 2026-12-04 · 47 open, 72 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **68%** of published signals actually triggered (1536 of 2246) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.97R per trade taken**, +1.34R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.97R**.
- Trades ran **2.67R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1051 | 64% | 673 | 81% | +1.89 | +1.21 | +1274.40 |
| 55–64 | 940 | 71% | 666 | 69% | +2.60 | +1.84 | +1728.93 |
| 65–74 (High) | 230 | 77% | 176 | 63% | +0.06 | +0.05 | +11.04 |
| 75+ (High) | 25 | 84% | 21 | 67% | +0.31 | +0.26 | +6.47 |

Spearman rank correlation between confidence and realised R: **0.007** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 674 | +2.84 | 1572 | +0.70 | +2.13 | 76% vs 72% |
| `ftfc-aligned` | 477 | +2.75 | 1769 | +0.97 | +1.78 | 72% vs 74% |
| `ftfc-opposed` | 477 | +2.75 | 1769 | +0.97 | +1.78 | 72% vs 74% |
| `base` | 2246 | +1.34 | 0 | +0.00 | +1.34 | 73% vs 0% |
| `rr-poor` | 1549 | +1.56 | 697 | +0.86 | +0.70 | 84% vs 41% |
| `reversal-backed` | 1244 | +1.47 | 1002 | +1.19 | +0.28 | 78% vs 68% |
| `close-location` | 1187 | +1.46 | 1059 | +1.21 | +0.25 | 76% vs 70% |
| `rr-ok` | 646 | +0.91 | 1600 | +1.52 | -0.62 | 40% vs 83% |
| `rr-strong` | 51 | +0.30 | 2195 | +1.37 | -1.07 | 44% vs 74% |
| `volume` | 520 | +0.03 | 1726 | +1.74 | -1.71 | 68% vs 75% |
| `ftfc-full` | 1767 | +0.97 | 479 | +2.74 | -1.77 | 74% vs 72% |
| `in-force` | 1052 | -0.02 | 1194 | +2.55 | -2.56 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 597 | 72% | 431 | 78% | -0.06 | -0.04 | -23.74 |
| 2-2 Continuation | 595 | 66% | 390 | 62% | +1.50 | +0.98 | +584.63 |
| 2-1-2 Reversal | 264 | 68% | 180 | 72% | -0.02 | -0.01 | -3.26 |
| 2-1-2 Continuation | 247 | 73% | 180 | 78% | +3.36 | +2.45 | +605.08 |
| Rev Strat (1-2-2) Reversal | 168 | 58% | 97 | 84% | +0.03 | +0.01 | +2.48 |
| 3-1-2 Reversal | 110 | 64% | 70 | 84% | +18.70 | +11.90 | +1309.08 |
| 3-2-2 Reversal | 107 | 63% | 67 | 82% | +8.09 | +5.06 | +541.83 |
| 3-2 Continuation | 105 | 84% | 88 | 72% | +0.02 | +0.02 | +2.15 |
| 1-1-2 Continuation | 53 | 62% | 33 | 67% | +0.08 | +0.05 | +2.60 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1411 | 65% | 915 | 73% | -0.01 | -0.01 | -13.66 |
| W | 620 | 71% | 443 | 76% | +1.27 | +0.90 | +561.00 |
| M | 215 | 83% | 178 | 70% | +13.90 | +11.50 | +2473.50 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1767 | 66% | 1161 | 74% | +1.47 | +0.97 | +1710.39 |
| Mixed | 477 | 79% | 375 | 72% | +3.49 | +2.75 | +1310.46 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1000 | 69% | 691 | 68% | +1.73 | +1.19 | +1194.45 |
| Reversal | 1246 | 68% | 845 | 78% | +2.16 | +1.47 | +1826.39 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1572 | 68% | 1073 | 72% | +1.03 | +0.70 | +1107.35 |
| Inside-bar compression (X-1-?) | 674 | 69% | 463 | 76% | +4.13 | +2.84 | +1913.50 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 96 | 18% | 17 | 100% | +178.61 | +31.63 | +3036.40 |
| AMD | 68 | 78% | 53 | 85% | +0.38 | +0.29 | +20.05 |
| TLT | 64 | 67% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| LTC-USD | 48 | 81% | 39 | 85% | +0.18 | +0.15 | +7.16 |
| BTC-USD | 55 | 84% | 46 | 78% | +0.18 | +0.15 | +8.06 |
| SOL-USD | 60 | 75% | 45 | 76% | +0.12 | +0.09 | +5.24 |
| XRP-USD | 69 | 64% | 44 | 73% | +0.11 | +0.07 | +5.03 |
| ETH-USD | 59 | 78% | 46 | 74% | +0.07 | +0.06 | +3.38 |
| HYPE-USD | 47 | 81% | 38 | 68% | +0.07 | +0.06 | +2.69 |
| XLK | 66 | 67% | 44 | 77% | +0.07 | +0.05 | +3.11 |
| META | 69 | 62% | 43 | 74% | +0.05 | +0.03 | +2.20 |
| XLU | 72 | 71% | 51 | 67% | +0.03 | +0.02 | +1.74 |
| EURUSD=X | 68 | 7% | 5 | 60% | +0.28 | +0.02 | +1.40 |
| SMH | 65 | 68% | 44 | 77% | +0.03 | +0.02 | +1.26 |
| DIA | 73 | 84% | 61 | 80% | +0.01 | +0.01 | +0.79 |
| DOGE-USD | 59 | 73% | 43 | 63% | +0.01 | +0.01 | +0.53 |
| NVDA | 72 | 63% | 45 | 73% | +0.00 | +0.00 | +0.22 |
| XLI | 70 | 71% | 50 | 84% | -0.00 | -0.00 | -0.09 |
| QQQ | 64 | 75% | 48 | 65% | -0.01 | -0.01 | -0.60 |
| AMZN | 64 | 80% | 51 | 82% | -0.02 | -0.02 | -1.05 |
| GC=F | 72 | 63% | 45 | 78% | -0.04 | -0.02 | -1.70 |
| MSFT | 61 | 77% | 47 | 79% | -0.05 | -0.04 | -2.18 |
| SPY | 54 | 72% | 39 | 69% | -0.08 | -0.05 | -2.94 |
| XLP | 67 | 67% | 45 | 67% | -0.08 | -0.05 | -3.67 |
| IWM | 72 | 65% | 47 | 70% | -0.09 | -0.06 | -4.17 |
| XLC | 64 | 80% | 51 | 78% | -0.08 | -0.07 | -4.19 |
| XLV | 71 | 70% | 50 | 66% | -0.11 | -0.08 | -5.56 |
| AAPL | 63 | 71% | 45 | 71% | -0.15 | -0.10 | -6.60 |
| XLF | 76 | 79% | 60 | 65% | -0.13 | -0.11 | -7.98 |
| XLE | 74 | 73% | 54 | 63% | -0.14 | -0.11 | -7.78 |
| XLY | 63 | 78% | 49 | 76% | -0.14 | -0.11 | -6.74 |
| TSLA | 59 | 73% | 43 | 74% | -0.16 | -0.11 | -6.68 |
| GLD | 77 | 68% | 52 | 71% | -0.18 | -0.12 | -9.42 |
| GOOGL | 65 | 82% | 53 | 57% | -0.40 | -0.32 | -21.09 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
