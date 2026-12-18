# Edge Report — live signal record

_Generated 2026-12-18_ · **2568** settled signals from 2026-08-17 to 2026-12-18 · 59 open, 46 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1767 of 2568) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.70R per trade taken**, +1.17R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.70R**.
- Trades ran **2.40R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1207 | 65% | 787 | 80% | +1.62 | +1.05 | +1271.36 |
| 55–64 | 1066 | 70% | 751 | 69% | +2.29 | +1.61 | +1718.02 |
| 65–74 (High) | 265 | 77% | 204 | 63% | +0.07 | +0.06 | +14.69 |
| 75+ (High) | 30 | 83% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.010** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 777 | +2.46 | 1791 | +0.61 | +1.85 | 75% vs 72% |
| `ftfc-aligned` | 548 | +2.39 | 2020 | +0.84 | +1.55 | 71% vs 74% |
| `ftfc-opposed` | 548 | +2.39 | 2020 | +0.84 | +1.55 | 71% vs 74% |
| `base` | 2568 | +1.17 | 0 | +0.00 | +1.17 | 73% vs 0% |
| `rr-poor` | 1777 | +1.36 | 791 | +0.76 | +0.60 | 84% vs 40% |
| `reversal-backed` | 1422 | +1.28 | 1146 | +1.03 | +0.25 | 78% vs 67% |
| `close-location` | 1377 | +1.25 | 1191 | +1.08 | +0.17 | 75% vs 71% |
| `rr-ok` | 730 | +0.80 | 1838 | +1.32 | -0.51 | 41% vs 82% |
| `rr-strong` | 61 | +0.16 | 2507 | +1.20 | -1.03 | 39% vs 74% |
| `volume` | 575 | +0.03 | 1993 | +1.50 | -1.48 | 66% vs 75% |
| `ftfc-full` | 2018 | +0.84 | 550 | +2.39 | -1.54 | 74% vs 71% |
| `in-force` | 1211 | -0.03 | 1357 | +2.24 | -2.27 | 75% vs 70% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 677 | 67% | 455 | 63% | +1.28 | +0.86 | +580.78 |
| 2-2 Reversal | 675 | 73% | 493 | 78% | -0.05 | -0.03 | -23.12 |
| 2-1-2 Reversal | 301 | 68% | 205 | 71% | -0.03 | -0.02 | -6.03 |
| 2-1-2 Continuation | 284 | 71% | 203 | 78% | +3.00 | +2.14 | +608.00 |
| Rev Strat (1-2-2) Reversal | 189 | 58% | 109 | 84% | +0.04 | +0.03 | +4.76 |
| 3-2-2 Reversal | 132 | 58% | 77 | 83% | +7.04 | +4.11 | +542.23 |
| 3-1-2 Reversal | 127 | 66% | 84 | 82% | +15.57 | +10.30 | +1307.98 |
| 3-2 Continuation | 118 | 85% | 100 | 65% | -0.07 | -0.06 | -7.22 |
| 1-1-2 Continuation | 65 | 63% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1586 | 65% | 1034 | 72% | -0.02 | -0.01 | -22.04 |
| W | 718 | 72% | 517 | 76% | +1.08 | +0.78 | +558.28 |
| M | 264 | 82% | 216 | 69% | +11.45 | +9.37 | +2473.88 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2018 | 66% | 1336 | 74% | +1.27 | +0.84 | +1698.26 |
| Mixed | 548 | 79% | 431 | 71% | +3.04 | +2.39 | +1311.86 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1144 | 70% | 799 | 67% | +1.48 | +1.04 | +1184.29 |
| Reversal | 1424 | 68% | 968 | 78% | +1.89 | +1.28 | +1825.83 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1791 | 69% | 1234 | 72% | +0.89 | +0.61 | +1097.44 |
| Inside-bar compression (X-1-?) | 777 | 69% | 533 | 75% | +3.59 | +2.46 | +1912.68 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 112 | 18% | 20 | 100% | +151.84 | +27.11 | +3036.74 |
| AMD | 77 | 81% | 62 | 82% | +0.29 | +0.23 | +17.72 |
| TLT | 72 | 67% | 48 | 81% | +0.33 | +0.22 | +16.03 |
| BTC-USD | 61 | 82% | 50 | 74% | +0.16 | +0.13 | +7.75 |
| LTC-USD | 56 | 79% | 44 | 80% | +0.15 | +0.12 | +6.65 |
| XRP-USD | 76 | 64% | 49 | 71% | +0.11 | +0.07 | +5.58 |
| SOL-USD | 64 | 73% | 47 | 74% | +0.10 | +0.07 | +4.48 |
| DOGE-USD | 65 | 75% | 49 | 65% | +0.07 | +0.06 | +3.58 |
| ETH-USD | 66 | 77% | 51 | 73% | +0.07 | +0.05 | +3.42 |
| EURUSD=X | 78 | 9% | 7 | 57% | +0.38 | +0.03 | +2.69 |
| SMH | 74 | 69% | 51 | 80% | +0.04 | +0.03 | +2.15 |
| META | 77 | 64% | 49 | 71% | +0.03 | +0.02 | +1.41 |
| HYPE-USD | 54 | 83% | 45 | 69% | +0.02 | +0.02 | +0.89 |
| DIA | 85 | 84% | 71 | 80% | +0.01 | +0.01 | +0.70 |
| MSFT | 69 | 77% | 53 | 79% | +0.01 | +0.00 | +0.31 |
| XLU | 85 | 73% | 62 | 68% | +0.01 | +0.00 | +0.38 |
| XLI | 84 | 74% | 62 | 84% | +0.00 | +0.00 | +0.00 |
| XLP | 79 | 71% | 56 | 70% | -0.00 | -0.00 | -0.24 |
| AMZN | 68 | 78% | 53 | 83% | -0.01 | -0.01 | -0.58 |
| XLK | 78 | 71% | 55 | 73% | -0.03 | -0.02 | -1.38 |
| QQQ | 76 | 78% | 59 | 66% | -0.04 | -0.03 | -2.16 |
| NVDA | 85 | 64% | 54 | 70% | -0.05 | -0.03 | -2.48 |
| GC=F | 75 | 61% | 46 | 76% | -0.06 | -0.04 | -2.70 |
| XLE | 86 | 71% | 61 | 67% | -0.06 | -0.04 | -3.49 |
| XLV | 81 | 73% | 59 | 68% | -0.07 | -0.05 | -4.11 |
| IWM | 81 | 67% | 54 | 72% | -0.08 | -0.05 | -4.15 |
| XLF | 87 | 77% | 67 | 69% | -0.09 | -0.07 | -6.16 |
| XLC | 74 | 77% | 57 | 75% | -0.10 | -0.08 | -5.94 |
| SPY | 66 | 74% | 49 | 65% | -0.11 | -0.08 | -5.40 |
| XLY | 71 | 76% | 54 | 76% | -0.14 | -0.11 | -7.68 |
| AAPL | 76 | 70% | 53 | 68% | -0.18 | -0.13 | -9.63 |
| GLD | 85 | 67% | 57 | 70% | -0.20 | -0.14 | -11.60 |
| TSLA | 70 | 74% | 52 | 69% | -0.25 | -0.19 | -13.01 |
| GOOGL | 75 | 81% | 61 | 61% | -0.32 | -0.26 | -19.64 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
