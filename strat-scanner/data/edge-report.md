# Edge Report — live signal record

_Generated 2026-12-12_ · **2426** settled signals from 2026-08-17 to 2026-12-11 · 48 open, 57 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1667 of 2426) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.81R per trade taken**, +1.24R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.81R**.
- Trades ran **2.51R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1130 | 65% | 729 | 80% | +1.74 | +1.12 | +1270.78 |
| 55–64 | 1012 | 71% | 716 | 69% | +2.41 | +1.71 | +1725.86 |
| 65–74 (High) | 254 | 78% | 197 | 63% | +0.06 | +0.05 | +12.80 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.007** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 743 | +2.58 | 1683 | +0.65 | +1.93 | 76% vs 72% |
| `ftfc-aligned` | 515 | +2.55 | 1911 | +0.89 | +1.66 | 71% vs 73% |
| `ftfc-opposed` | 515 | +2.55 | 1911 | +0.89 | +1.66 | 71% vs 73% |
| `base` | 2426 | +1.24 | 0 | +0.00 | +1.24 | 73% vs 0% |
| `rr-poor` | 1671 | +1.45 | 755 | +0.79 | +0.65 | 84% vs 40% |
| `reversal-backed` | 1348 | +1.35 | 1078 | +1.11 | +0.25 | 78% vs 67% |
| `close-location` | 1287 | +1.34 | 1139 | +1.13 | +0.22 | 75% vs 71% |
| `rr-ok` | 695 | +0.85 | 1731 | +1.40 | -0.55 | 41% vs 82% |
| `rr-strong` | 60 | +0.17 | 2366 | +1.27 | -1.10 | 39% vs 74% |
| `volume` | 550 | +0.03 | 1876 | +1.60 | -1.57 | 66% vs 75% |
| `ftfc-full` | 1909 | +0.89 | 517 | +2.54 | -1.65 | 73% vs 71% |
| `in-force` | 1129 | -0.02 | 1297 | +2.35 | -2.37 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 636 | 73% | 463 | 78% | -0.05 | -0.04 | -25.08 |
| 2-2 Continuation | 631 | 66% | 419 | 61% | +1.38 | +0.92 | +579.70 |
| 2-1-2 Reversal | 289 | 69% | 200 | 71% | -0.02 | -0.02 | -4.79 |
| 2-1-2 Continuation | 268 | 72% | 194 | 79% | +3.15 | +2.28 | +611.77 |
| Rev Strat (1-2-2) Reversal | 181 | 58% | 105 | 84% | +0.02 | +0.01 | +2.27 |
| 3-1-2 Reversal | 122 | 66% | 81 | 83% | +16.15 | +10.72 | +1308.32 |
| 3-2-2 Reversal | 122 | 57% | 70 | 83% | +7.74 | +4.44 | +542.03 |
| 3-2 Continuation | 113 | 84% | 95 | 68% | -0.03 | -0.02 | -2.60 |
| 1-1-2 Continuation | 64 | 63% | 40 | 70% | +0.10 | +0.06 | +3.88 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1497 | 65% | 973 | 72% | -0.02 | -0.01 | -16.98 |
| W | 673 | 72% | 485 | 76% | +1.15 | +0.83 | +558.07 |
| M | 256 | 82% | 209 | 69% | +11.84 | +9.67 | +2474.42 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1909 | 66% | 1259 | 73% | +1.35 | +0.89 | +1701.67 |
| Mixed | 515 | 79% | 408 | 71% | +3.22 | +2.55 | +1313.83 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1076 | 70% | 748 | 67% | +1.59 | +1.11 | +1192.75 |
| Reversal | 1350 | 68% | 919 | 78% | +1.98 | +1.35 | +1822.76 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1683 | 68% | 1152 | 72% | +0.95 | +0.65 | +1096.33 |
| Inside-bar compression (X-1-?) | 743 | 69% | 515 | 76% | +3.73 | +2.58 | +1919.18 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 107 | 18% | 19 | 100% | +159.82 | +28.38 | +3036.65 |
| AMD | 72 | 79% | 57 | 82% | +0.33 | +0.26 | +18.56 |
| TLT | 68 | 68% | 46 | 80% | +0.35 | +0.24 | +15.99 |
| LTC-USD | 52 | 81% | 42 | 81% | +0.18 | +0.15 | +7.62 |
| BTC-USD | 58 | 83% | 48 | 75% | +0.16 | +0.13 | +7.67 |
| XRP-USD | 73 | 64% | 47 | 72% | +0.15 | +0.10 | +7.00 |
| SOL-USD | 62 | 74% | 46 | 76% | +0.12 | +0.09 | +5.48 |
| DOGE-USD | 63 | 75% | 47 | 64% | +0.07 | +0.05 | +3.15 |
| ETH-USD | 63 | 78% | 49 | 71% | +0.06 | +0.05 | +3.07 |
| HYPE-USD | 52 | 83% | 43 | 70% | +0.04 | +0.04 | +1.89 |
| EURUSD=X | 73 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 69 | 67% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| META | 73 | 63% | 46 | 74% | +0.04 | +0.02 | +1.61 |
| NVDA | 80 | 63% | 50 | 76% | +0.03 | +0.02 | +1.72 |
| XLU | 79 | 73% | 58 | 67% | +0.01 | +0.01 | +0.78 |
| XLK | 73 | 68% | 50 | 74% | +0.01 | +0.01 | +0.68 |
| DIA | 81 | 83% | 67 | 79% | -0.00 | -0.00 | -0.31 |
| XLI | 79 | 73% | 58 | 83% | -0.01 | -0.01 | -0.58 |
| MSFT | 64 | 78% | 50 | 80% | -0.01 | -0.01 | -0.58 |
| AMZN | 65 | 80% | 52 | 83% | -0.01 | -0.01 | -0.63 |
| XLP | 74 | 70% | 52 | 69% | -0.04 | -0.03 | -2.02 |
| GC=F | 74 | 62% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| QQQ | 71 | 77% | 55 | 64% | -0.06 | -0.04 | -3.06 |
| XLV | 78 | 72% | 56 | 68% | -0.08 | -0.06 | -4.38 |
| IWM | 77 | 65% | 50 | 70% | -0.09 | -0.06 | -4.62 |
| XLE | 77 | 71% | 55 | 64% | -0.09 | -0.06 | -5.00 |
| XLF | 82 | 78% | 64 | 67% | -0.10 | -0.08 | -6.51 |
| XLC | 68 | 78% | 53 | 75% | -0.11 | -0.09 | -5.85 |
| XLY | 67 | 78% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| SPY | 60 | 73% | 44 | 64% | -0.15 | -0.11 | -6.49 |
| AAPL | 70 | 70% | 49 | 69% | -0.16 | -0.11 | -7.63 |
| GLD | 83 | 66% | 55 | 69% | -0.22 | -0.14 | -11.99 |
| TSLA | 68 | 75% | 51 | 71% | -0.24 | -0.18 | -12.01 |
| GOOGL | 71 | 82% | 58 | 59% | -0.34 | -0.28 | -19.91 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
