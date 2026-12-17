# Edge Report — live signal record

_Generated 2026-12-17_ · **2533** settled signals from 2026-08-17 to 2026-12-17 · 62 open, 39 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1738 of 2533) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.73R per trade taken**, +1.19R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.73R**.
- Trades ran **2.42R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1190 | 65% | 774 | 80% | +1.64 | +1.07 | +1272.88 |
| 55–64 | 1050 | 70% | 737 | 69% | +2.34 | +1.64 | +1721.74 |
| 65–74 (High) | 263 | 77% | 202 | 62% | +0.07 | +0.05 | +13.60 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.005** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 774 | +2.47 | 1759 | +0.63 | +1.85 | 75% vs 72% |
| `ftfc-aligned` | 542 | +2.42 | 1991 | +0.85 | +1.57 | 71% vs 74% |
| `ftfc-opposed` | 542 | +2.42 | 1991 | +0.85 | +1.57 | 71% vs 74% |
| `base` | 2533 | +1.19 | 0 | +0.00 | +1.19 | 73% vs 0% |
| `rr-poor` | 1750 | +1.38 | 783 | +0.77 | +0.61 | 84% vs 41% |
| `reversal-backed` | 1400 | +1.30 | 1133 | +1.05 | +0.25 | 78% vs 68% |
| `close-location` | 1353 | +1.28 | 1180 | +1.09 | +0.19 | 75% vs 70% |
| `rr-ok` | 722 | +0.82 | 1811 | +1.34 | -0.52 | 41% vs 82% |
| `rr-strong` | 61 | +0.16 | 2472 | +1.22 | -1.05 | 39% vs 74% |
| `volume` | 570 | +0.03 | 1963 | +1.53 | -1.50 | 66% vs 75% |
| `ftfc-full` | 1989 | +0.86 | 544 | +2.41 | -1.56 | 74% vs 71% |
| `in-force` | 1183 | -0.02 | 1350 | +2.25 | -2.28 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 668 | 67% | 446 | 63% | +1.31 | +0.88 | +585.50 |
| 2-2 Reversal | 657 | 73% | 478 | 77% | -0.05 | -0.04 | -25.77 |
| 2-1-2 Reversal | 301 | 68% | 205 | 71% | -0.03 | -0.02 | -6.03 |
| 2-1-2 Continuation | 282 | 72% | 202 | 78% | +3.01 | +2.16 | +609.00 |
| Rev Strat (1-2-2) Reversal | 189 | 58% | 109 | 84% | +0.04 | +0.03 | +4.76 |
| 3-2-2 Reversal | 129 | 59% | 76 | 83% | +7.13 | +4.20 | +541.63 |
| 3-1-2 Reversal | 126 | 66% | 83 | 82% | +15.75 | +10.38 | +1307.32 |
| 3-2 Continuation | 116 | 84% | 98 | 66% | -0.05 | -0.04 | -4.87 |
| 1-1-2 Continuation | 65 | 63% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1556 | 65% | 1009 | 72% | -0.02 | -0.01 | -21.20 |
| W | 714 | 72% | 514 | 77% | +1.09 | +0.79 | +560.60 |
| M | 263 | 82% | 215 | 69% | +11.51 | +9.41 | +2474.88 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1989 | 66% | 1312 | 74% | +1.30 | +0.86 | +1702.03 |
| Mixed | 542 | 79% | 426 | 71% | +3.08 | +2.42 | +1312.25 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1131 | 70% | 787 | 68% | +1.52 | +1.05 | +1192.36 |
| Reversal | 1402 | 68% | 951 | 78% | +1.92 | +1.30 | +1821.92 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1759 | 69% | 1207 | 72% | +0.91 | +0.63 | +1101.26 |
| Inside-bar compression (X-1-?) | 774 | 69% | 531 | 75% | +3.60 | +2.47 | +1913.02 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 112 | 18% | 20 | 100% | +151.84 | +27.11 | +3036.74 |
| AMD | 75 | 80% | 60 | 83% | +0.31 | +0.25 | +18.72 |
| TLT | 72 | 67% | 48 | 81% | +0.33 | +0.22 | +16.03 |
| BTC-USD | 61 | 82% | 50 | 74% | +0.16 | +0.13 | +7.75 |
| LTC-USD | 55 | 80% | 44 | 80% | +0.15 | +0.12 | +6.65 |
| XRP-USD | 75 | 64% | 48 | 73% | +0.15 | +0.09 | +7.12 |
| SOL-USD | 64 | 73% | 47 | 74% | +0.10 | +0.07 | +4.48 |
| DOGE-USD | 65 | 75% | 49 | 65% | +0.07 | +0.06 | +3.58 |
| ETH-USD | 65 | 77% | 50 | 72% | +0.06 | +0.05 | +3.21 |
| EURUSD=X | 78 | 9% | 7 | 57% | +0.38 | +0.03 | +2.69 |
| SMH | 72 | 68% | 49 | 80% | +0.04 | +0.03 | +2.15 |
| HYPE-USD | 54 | 83% | 45 | 69% | +0.02 | +0.02 | +0.89 |
| XLK | 75 | 69% | 52 | 75% | +0.02 | +0.01 | +1.09 |
| MSFT | 67 | 76% | 51 | 80% | +0.02 | +0.01 | +0.92 |
| META | 75 | 63% | 47 | 72% | +0.01 | +0.01 | +0.61 |
| DIA | 84 | 83% | 70 | 80% | -0.00 | -0.00 | -0.15 |
| XLU | 84 | 73% | 61 | 67% | -0.00 | -0.00 | -0.22 |
| XLP | 79 | 71% | 56 | 70% | -0.00 | -0.00 | -0.24 |
| XLI | 83 | 73% | 61 | 84% | -0.00 | -0.00 | -0.27 |
| NVDA | 83 | 63% | 52 | 73% | -0.01 | -0.00 | -0.28 |
| AMZN | 66 | 79% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| GC=F | 75 | 61% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| QQQ | 74 | 77% | 57 | 65% | -0.05 | -0.04 | -3.05 |
| XLE | 84 | 71% | 60 | 67% | -0.07 | -0.05 | -3.92 |
| XLV | 81 | 73% | 59 | 68% | -0.07 | -0.05 | -4.11 |
| IWM | 80 | 66% | 53 | 72% | -0.08 | -0.05 | -4.36 |
| XLF | 85 | 78% | 66 | 68% | -0.10 | -0.08 | -6.51 |
| XLC | 72 | 78% | 56 | 75% | -0.11 | -0.08 | -5.94 |
| SPY | 64 | 75% | 48 | 65% | -0.11 | -0.08 | -5.40 |
| XLY | 71 | 76% | 54 | 76% | -0.14 | -0.11 | -7.68 |
| AAPL | 76 | 70% | 53 | 68% | -0.18 | -0.13 | -9.63 |
| GLD | 84 | 67% | 56 | 70% | -0.21 | -0.14 | -11.60 |
| TSLA | 69 | 74% | 51 | 71% | -0.24 | -0.17 | -12.01 |
| GOOGL | 74 | 81% | 60 | 60% | -0.33 | -0.27 | -19.64 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
