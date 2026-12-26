# Edge Report — live signal record

_Generated 2026-12-26_ · **2726** settled signals from 2026-08-17 to 2026-12-25 · 43 open, 39 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1883 of 2726) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.59R per trade taken**, +1.10R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.59R**.
- Trades ran **2.28R** in favour at best and **0.64R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1280 | 65% | 835 | 80% | +1.51 | +0.99 | +1262.63 |
| 55–64 | 1128 | 71% | 800 | 69% | +2.14 | +1.52 | +1715.95 |
| 65–74 (High) | 286 | 78% | 222 | 62% | +0.04 | +0.03 | +8.76 |
| 75+ (High) | 32 | 81% | 26 | 62% | +0.19 | +0.16 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.001** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 826 | +2.30 | 1900 | +0.57 | +1.73 | 74% vs 72% |
| `ftfc-aligned` | 585 | +2.22 | 2141 | +0.79 | +1.43 | 70% vs 74% |
| `ftfc-opposed` | 585 | +2.22 | 2141 | +0.79 | +1.43 | 70% vs 74% |
| `base` | 2726 | +1.10 | 0 | +0.00 | +1.10 | 73% vs 0% |
| `rr-poor` | 1894 | +1.27 | 832 | +0.70 | +0.57 | 84% vs 39% |
| `reversal-backed` | 1516 | +1.20 | 1210 | +0.97 | +0.23 | 77% vs 67% |
| `close-location` | 1478 | +1.16 | 1248 | +1.02 | +0.14 | 75% vs 70% |
| `rr-ok` | 766 | +0.76 | 1960 | +1.23 | -0.48 | 40% vs 82% |
| `rr-strong` | 66 | +0.07 | 2660 | +1.12 | -1.05 | 35% vs 74% |
| `volume` | 604 | +0.03 | 2122 | +1.40 | -1.38 | 67% vs 74% |
| `ftfc-full` | 2139 | +0.79 | 587 | +2.21 | -1.42 | 74% vs 70% |
| `in-force` | 1296 | -0.04 | 1430 | +2.12 | -2.16 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 721 | 74% | 531 | 78% | -0.05 | -0.04 | -25.49 |
| 2-2 Continuation | 720 | 68% | 487 | 64% | +1.19 | +0.80 | +577.49 |
| 2-1-2 Reversal | 325 | 69% | 223 | 70% | -0.05 | -0.03 | -10.94 |
| 2-1-2 Continuation | 298 | 72% | 214 | 77% | +2.82 | +2.03 | +603.72 |
| Rev Strat (1-2-2) Reversal | 199 | 57% | 114 | 83% | +0.04 | +0.02 | +4.01 |
| 3-2-2 Reversal | 138 | 59% | 81 | 81% | +6.69 | +3.93 | +541.98 |
| 3-1-2 Reversal | 135 | 65% | 88 | 82% | +14.85 | +9.68 | +1307.05 |
| 3-2 Continuation | 122 | 85% | 104 | 65% | -0.08 | -0.07 | -8.17 |
| 1-1-2 Continuation | 68 | 60% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1680 | 66% | 1102 | 73% | -0.03 | -0.02 | -28.27 |
| W | 773 | 72% | 556 | 76% | +1.00 | +0.72 | +554.70 |
| M | 273 | 82% | 225 | 67% | +10.96 | +9.03 | +2465.96 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2139 | 67% | 1423 | 74% | +1.19 | +0.79 | +1693.02 |
| Mixed | 585 | 79% | 460 | 70% | +2.82 | +2.22 | +1299.37 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1208 | 70% | 846 | 67% | +1.39 | +0.97 | +1175.77 |
| Reversal | 1518 | 68% | 1037 | 77% | +1.75 | +1.20 | +1816.62 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1900 | 69% | 1317 | 72% | +0.83 | +0.57 | +1089.82 |
| Inside-bar compression (X-1-?) | 826 | 69% | 566 | 74% | +3.36 | +2.30 | +1902.57 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 118 | 17% | 20 | 100% | +151.84 | +25.74 | +3036.74 |
| TLT | 73 | 67% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| AMD | 81 | 80% | 65 | 82% | +0.26 | +0.21 | +16.72 |
| BTC-USD | 64 | 80% | 51 | 75% | +0.15 | +0.12 | +7.76 |
| LTC-USD | 60 | 77% | 46 | 78% | +0.13 | +0.10 | +6.19 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| DOGE-USD | 69 | 75% | 52 | 65% | +0.07 | +0.05 | +3.57 |
| EURUSD=X | 86 | 9% | 8 | 50% | +0.50 | +0.05 | +4.00 |
| SOL-USD | 68 | 74% | 50 | 72% | +0.05 | +0.04 | +2.68 |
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
| XLY | 75 | 75% | 56 | 77% | -0.11 | -0.08 | -5.93 |
| AAPL | 84 | 71% | 60 | 67% | -0.17 | -0.12 | -10.47 |
| GLD | 88 | 68% | 60 | 68% | -0.23 | -0.16 | -13.77 |
| TSLA | 74 | 72% | 53 | 70% | -0.24 | -0.17 | -12.94 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
