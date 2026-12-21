# Edge Report — live signal record

_Generated 2026-12-21_ · **2634** settled signals from 2026-08-17 to 2026-12-21 · 45 open, 31 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1811 of 2634) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.66R per trade taken**, +1.14R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.66R**.
- Trades ran **2.35R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1242 | 65% | 807 | 80% | +1.57 | +1.02 | +1267.57 |
| 55–64 | 1087 | 70% | 766 | 68% | +2.24 | +1.58 | +1713.42 |
| 65–74 (High) | 275 | 77% | 213 | 62% | +0.05 | +0.04 | +11.59 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.004** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 797 | +2.39 | 1837 | +0.59 | +1.80 | 74% vs 72% |
| `ftfc-aligned` | 564 | +2.32 | 2070 | +0.82 | +1.50 | 70% vs 74% |
| `ftfc-opposed` | 564 | +2.32 | 2070 | +0.82 | +1.50 | 70% vs 74% |
| `base` | 2634 | +1.14 | 0 | +0.00 | +1.14 | 73% vs 0% |
| `rr-poor` | 1822 | +1.32 | 812 | +0.72 | +0.60 | 84% vs 40% |
| `reversal-backed` | 1458 | +1.25 | 1176 | +1.00 | +0.25 | 78% vs 67% |
| `close-location` | 1420 | +1.21 | 1214 | +1.06 | +0.15 | 74% vs 70% |
| `rr-ok` | 749 | +0.77 | 1885 | +1.28 | -0.51 | 40% vs 82% |
| `rr-strong` | 63 | +0.13 | 2571 | +1.16 | -1.04 | 38% vs 74% |
| `volume` | 590 | +0.03 | 2044 | +1.46 | -1.43 | 66% vs 74% |
| `ftfc-full` | 2068 | +0.82 | 566 | +2.31 | -1.49 | 74% vs 70% |
| `in-force` | 1241 | -0.03 | 1393 | +2.18 | -2.21 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 701 | 67% | 469 | 63% | +1.23 | +0.82 | +576.24 |
| 2-2 Reversal | 692 | 74% | 509 | 78% | -0.05 | -0.04 | -25.89 |
| 2-1-2 Reversal | 313 | 68% | 213 | 71% | -0.03 | -0.02 | -6.95 |
| 2-1-2 Continuation | 289 | 72% | 207 | 76% | +2.92 | +2.09 | +604.00 |
| Rev Strat (1-2-2) Reversal | 191 | 58% | 110 | 84% | +0.03 | +0.02 | +3.76 |
| 3-2-2 Reversal | 135 | 58% | 78 | 83% | +6.97 | +4.03 | +543.98 |
| 3-1-2 Reversal | 129 | 65% | 84 | 82% | +15.57 | +10.14 | +1307.98 |
| 3-2 Continuation | 118 | 85% | 100 | 65% | -0.07 | -0.06 | -7.22 |
| 1-1-2 Continuation | 66 | 62% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1623 | 65% | 1058 | 72% | -0.03 | -0.02 | -26.46 |
| W | 743 | 72% | 533 | 76% | +1.04 | +0.75 | +555.22 |
| M | 268 | 82% | 220 | 68% | +11.23 | +9.22 | +2469.88 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2068 | 66% | 1369 | 74% | +1.24 | +0.82 | +1692.55 |
| Mixed | 564 | 78% | 442 | 70% | +2.95 | +2.32 | +1306.09 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1174 | 70% | 817 | 67% | +1.44 | +1.00 | +1175.75 |
| Reversal | 1460 | 68% | 994 | 78% | +1.83 | +1.25 | +1822.88 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1837 | 69% | 1266 | 72% | +0.86 | +0.59 | +1090.88 |
| Inside-bar compression (X-1-?) | 797 | 68% | 545 | 74% | +3.50 | +2.39 | +1907.76 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 115 | 17% | 20 | 100% | +151.84 | +26.41 | +3036.74 |
| AMD | 78 | 79% | 62 | 82% | +0.29 | +0.23 | +17.72 |
| TLT | 73 | 67% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| BTC-USD | 64 | 80% | 51 | 75% | +0.15 | +0.12 | +7.76 |
| LTC-USD | 59 | 78% | 46 | 78% | +0.13 | +0.10 | +6.19 |
| XRP-USD | 79 | 65% | 51 | 71% | +0.09 | +0.06 | +4.59 |
| DOGE-USD | 66 | 74% | 49 | 65% | +0.07 | +0.05 | +3.58 |
| SOL-USD | 66 | 73% | 48 | 73% | +0.07 | +0.05 | +3.48 |
| ETH-USD | 68 | 78% | 53 | 72% | +0.05 | +0.04 | +2.45 |
| EURUSD=X | 80 | 9% | 7 | 57% | +0.38 | +0.03 | +2.69 |
| META | 77 | 64% | 49 | 71% | +0.03 | +0.02 | +1.41 |
| HYPE-USD | 55 | 82% | 45 | 69% | +0.02 | +0.02 | +0.89 |
| SMH | 78 | 71% | 55 | 78% | +0.01 | +0.01 | +0.78 |
| DIA | 85 | 84% | 71 | 80% | +0.01 | +0.01 | +0.70 |
| XLU | 86 | 73% | 63 | 68% | +0.01 | +0.01 | +0.45 |
| XLI | 85 | 74% | 63 | 84% | +0.00 | +0.00 | +0.27 |
| XLP | 80 | 71% | 57 | 70% | -0.00 | -0.00 | -0.24 |
| AMZN | 70 | 79% | 55 | 82% | -0.03 | -0.02 | -1.54 |
| MSFT | 73 | 77% | 56 | 77% | -0.03 | -0.03 | -1.94 |
| NVDA | 85 | 64% | 54 | 70% | -0.05 | -0.03 | -2.48 |
| QQQ | 80 | 78% | 62 | 66% | -0.04 | -0.03 | -2.67 |
| GC=F | 76 | 62% | 47 | 77% | -0.06 | -0.03 | -2.59 |
| XLK | 81 | 72% | 58 | 71% | -0.06 | -0.04 | -3.27 |
| XLE | 90 | 71% | 64 | 67% | -0.07 | -0.05 | -4.44 |
| IWM | 81 | 67% | 54 | 72% | -0.08 | -0.05 | -4.15 |
| XLV | 83 | 73% | 61 | 67% | -0.08 | -0.06 | -4.83 |
| SPY | 69 | 74% | 51 | 67% | -0.10 | -0.07 | -5.02 |
| XLC | 76 | 76% | 58 | 76% | -0.10 | -0.08 | -5.94 |
| XLF | 89 | 78% | 69 | 68% | -0.10 | -0.08 | -7.11 |
| XLY | 72 | 76% | 55 | 76% | -0.11 | -0.08 | -5.93 |
| AAPL | 80 | 70% | 56 | 68% | -0.17 | -0.12 | -9.47 |
| GLD | 86 | 67% | 58 | 69% | -0.22 | -0.15 | -12.92 |
| TSLA | 72 | 72% | 52 | 69% | -0.25 | -0.18 | -13.01 |
| GOOGL | 77 | 81% | 62 | 61% | -0.32 | -0.25 | -19.55 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
