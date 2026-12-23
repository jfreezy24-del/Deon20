# Edge Report — live signal record

_Generated 2026-12-23_ · **2661** settled signals from 2026-08-17 to 2026-12-22 · 41 open, 43 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1828 of 2661) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 4% timed out.
- **Expectancy +1.64R per trade taken**, +1.13R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.64R**.
- Trades ran **2.34R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1252 | 65% | 812 | 80% | +1.56 | +1.01 | +1265.60 |
| 55–64 | 1099 | 71% | 776 | 68% | +2.21 | +1.56 | +1713.45 |
| 65–74 (High) | 279 | 77% | 215 | 62% | +0.06 | +0.04 | +11.92 |
| 75+ (High) | 31 | 81% | 25 | 64% | +0.24 | +0.20 | +6.06 |

Spearman rank correlation between confidence and realised R: **0.006** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 804 | +2.37 | 1857 | +0.59 | +1.78 | 74% vs 72% |
| `ftfc-aligned` | 567 | +2.30 | 2094 | +0.81 | +1.49 | 70% vs 74% |
| `ftfc-opposed` | 567 | +2.30 | 2094 | +0.81 | +1.49 | 70% vs 74% |
| `base` | 2661 | +1.13 | 0 | +0.00 | +1.13 | 73% vs 0% |
| `rr-poor` | 1839 | +1.31 | 822 | +0.71 | +0.60 | 84% vs 39% |
| `reversal-backed` | 1474 | +1.24 | 1187 | +0.99 | +0.25 | 78% vs 67% |
| `close-location` | 1434 | +1.20 | 1227 | +1.05 | +0.15 | 75% vs 70% |
| `rr-ok` | 758 | +0.76 | 1903 | +1.27 | -0.51 | 40% vs 82% |
| `rr-strong` | 64 | +0.11 | 2597 | +1.15 | -1.04 | 37% vs 74% |
| `volume` | 602 | +0.03 | 2059 | +1.45 | -1.42 | 67% vs 74% |
| `ftfc-full` | 2092 | +0.81 | 569 | +2.29 | -1.48 | 74% vs 70% |
| `in-force` | 1252 | -0.03 | 1409 | +2.16 | -2.19 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 706 | 67% | 474 | 63% | +1.21 | +0.81 | +574.65 |
| 2-2 Reversal | 703 | 73% | 515 | 77% | -0.05 | -0.03 | -24.24 |
| 2-1-2 Reversal | 317 | 68% | 215 | 71% | -0.04 | -0.02 | -7.70 |
| 2-1-2 Continuation | 291 | 71% | 207 | 76% | +2.92 | +2.08 | +604.00 |
| Rev Strat (1-2-2) Reversal | 192 | 58% | 111 | 84% | +0.03 | +0.02 | +3.84 |
| 3-2-2 Reversal | 135 | 58% | 78 | 83% | +6.97 | +4.03 | +543.98 |
| 3-1-2 Reversal | 129 | 65% | 84 | 82% | +15.57 | +10.14 | +1307.98 |
| 3-2 Continuation | 121 | 85% | 103 | 65% | -0.08 | -0.07 | -8.22 |
| 1-1-2 Continuation | 67 | 61% | 41 | 68% | +0.07 | +0.04 | +2.73 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1636 | 65% | 1065 | 72% | -0.03 | -0.02 | -27.95 |
| W | 756 | 72% | 542 | 76% | +1.03 | +0.74 | +556.10 |
| M | 269 | 82% | 221 | 67% | +11.17 | +9.18 | +2468.88 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2092 | 66% | 1383 | 74% | +1.22 | +0.81 | +1692.62 |
| Mixed | 567 | 78% | 445 | 70% | +2.93 | +2.30 | +1304.40 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1185 | 70% | 825 | 67% | +1.42 | +0.99 | +1173.16 |
| Reversal | 1476 | 68% | 1003 | 78% | +1.82 | +1.24 | +1823.86 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1857 | 69% | 1281 | 72% | +0.85 | +0.59 | +1090.01 |
| Inside-bar compression (X-1-?) | 804 | 68% | 547 | 74% | +3.49 | +2.37 | +1907.01 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 117 | 17% | 20 | 100% | +151.84 | +25.96 | +3036.74 |
| AMD | 78 | 79% | 62 | 82% | +0.29 | +0.23 | +17.72 |
| TLT | 73 | 67% | 49 | 82% | +0.33 | +0.22 | +16.03 |
| BTC-USD | 64 | 80% | 51 | 75% | +0.15 | +0.12 | +7.76 |
| LTC-USD | 59 | 78% | 46 | 78% | +0.13 | +0.10 | +6.19 |
| XRP-USD | 80 | 65% | 52 | 71% | +0.09 | +0.06 | +4.70 |
| DOGE-USD | 67 | 75% | 50 | 66% | +0.07 | +0.05 | +3.60 |
| SOL-USD | 66 | 73% | 48 | 73% | +0.07 | +0.05 | +3.48 |
| EURUSD=X | 82 | 10% | 8 | 50% | +0.50 | +0.05 | +4.00 |
| ETH-USD | 69 | 78% | 54 | 70% | +0.03 | +0.02 | +1.45 |
| META | 79 | 62% | 49 | 71% | +0.03 | +0.02 | +1.41 |
| SMH | 79 | 70% | 55 | 78% | +0.01 | +0.01 | +0.78 |
| DIA | 85 | 84% | 71 | 80% | +0.01 | +0.01 | +0.70 |
| XLU | 86 | 73% | 63 | 68% | +0.01 | +0.01 | +0.45 |
| XLI | 85 | 74% | 63 | 84% | +0.00 | +0.00 | +0.27 |
| XLP | 81 | 72% | 58 | 71% | -0.00 | -0.00 | -0.16 |
| HYPE-USD | 56 | 82% | 46 | 67% | -0.00 | -0.00 | -0.11 |
| AMZN | 72 | 79% | 57 | 82% | -0.03 | -0.02 | -1.54 |
| MSFT | 74 | 76% | 56 | 77% | -0.03 | -0.03 | -1.94 |
| NVDA | 85 | 64% | 54 | 70% | -0.05 | -0.03 | -2.48 |
| QQQ | 80 | 78% | 62 | 66% | -0.04 | -0.03 | -2.67 |
| XLK | 82 | 72% | 59 | 71% | -0.05 | -0.04 | -3.02 |
| XLE | 90 | 71% | 64 | 67% | -0.07 | -0.05 | -4.44 |
| GC=F | 80 | 63% | 50 | 74% | -0.08 | -0.05 | -3.96 |
| IWM | 82 | 67% | 55 | 73% | -0.08 | -0.05 | -4.14 |
| XLV | 83 | 73% | 61 | 67% | -0.08 | -0.06 | -4.83 |
| SPY | 70 | 74% | 52 | 67% | -0.10 | -0.07 | -5.02 |
| XLC | 76 | 76% | 58 | 76% | -0.10 | -0.08 | -5.94 |
| XLF | 89 | 78% | 69 | 68% | -0.10 | -0.08 | -7.11 |
| XLY | 73 | 75% | 55 | 76% | -0.11 | -0.08 | -5.93 |
| AAPL | 82 | 71% | 58 | 67% | -0.17 | -0.12 | -10.11 |
| GLD | 86 | 67% | 58 | 69% | -0.22 | -0.15 | -12.92 |
| TSLA | 73 | 71% | 52 | 69% | -0.25 | -0.18 | -13.01 |
| GOOGL | 78 | 81% | 63 | 62% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
