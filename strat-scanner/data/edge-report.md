# Edge Report — live signal record

_Generated 2026-12-08_ · **2331** settled signals from 2026-08-17 to 2026-12-08 · 60 open, 44 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1605 of 2331) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 22% stopped out, 4% timed out.
- **Expectancy +1.88R per trade taken**, +1.29R per signal published.
- Promised **0.70R** to target 1 on average; delivered **+1.88R**.
- Trades ran **2.58R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1084 | 64% | 698 | 81% | +1.83 | +1.18 | +1275.16 |
| 55–64 | 975 | 71% | 694 | 69% | +2.49 | +1.77 | +1727.35 |
| 65–74 (High) | 243 | 77% | 188 | 62% | +0.04 | +0.03 | +7.31 |
| 75+ (High) | 29 | 86% | 25 | 64% | +0.24 | +0.21 | +6.06 |

Spearman rank correlation between confidence and realised R: **-0.000** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 713 | +2.68 | 1618 | +0.68 | +2.00 | 76% vs 72% |
| `ftfc-aligned` | 498 | +2.63 | 1833 | +0.93 | +1.70 | 72% vs 74% |
| `ftfc-opposed` | 498 | +2.63 | 1833 | +0.93 | +1.70 | 72% vs 74% |
| `base` | 2331 | +1.29 | 0 | +0.00 | +1.29 | 73% vs 0% |
| `rr-poor` | 1604 | +1.51 | 727 | +0.82 | +0.69 | 84% vs 41% |
| `reversal-backed` | 1288 | +1.42 | 1043 | +1.14 | +0.27 | 78% vs 68% |
| `close-location` | 1236 | +1.40 | 1095 | +1.18 | +0.22 | 75% vs 71% |
| `rr-ok` | 670 | +0.87 | 1661 | +1.46 | -0.59 | 41% vs 83% |
| `rr-strong` | 57 | +0.21 | 2274 | +1.32 | -1.11 | 41% vs 74% |
| `volume` | 532 | +0.03 | 1799 | +1.67 | -1.64 | 67% vs 75% |
| `ftfc-full` | 1831 | +0.93 | 500 | +2.62 | -1.69 | 74% vs 72% |
| `in-force` | 1096 | -0.02 | 1235 | +2.46 | -2.49 | 75% vs 71% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Continuation | 613 | 66% | 403 | 62% | +1.44 | +0.95 | +580.90 |
| 2-2 Reversal | 612 | 73% | 444 | 78% | -0.05 | -0.04 | -23.19 |
| 2-1-2 Reversal | 278 | 69% | 191 | 71% | -0.03 | -0.02 | -5.36 |
| 2-1-2 Continuation | 257 | 74% | 189 | 79% | +3.22 | +2.37 | +608.52 |
| Rev Strat (1-2-2) Reversal | 172 | 58% | 100 | 84% | +0.03 | +0.02 | +2.72 |
| 3-1-2 Reversal | 117 | 66% | 77 | 83% | +16.99 | +11.18 | +1308.56 |
| 3-2-2 Reversal | 111 | 63% | 70 | 83% | +7.74 | +4.88 | +542.03 |
| 3-2 Continuation | 110 | 84% | 92 | 70% | -0.01 | -0.01 | -0.68 |
| 1-1-2 Continuation | 61 | 64% | 39 | 69% | +0.06 | +0.04 | +2.40 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1445 | 65% | 940 | 73% | -0.02 | -0.01 | -15.74 |
| W | 646 | 72% | 466 | 76% | +1.20 | +0.87 | +559.83 |
| M | 240 | 83% | 199 | 69% | +12.42 | +10.30 | +2471.79 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 1831 | 66% | 1213 | 74% | +1.41 | +0.93 | +1706.12 |
| Mixed | 498 | 79% | 392 | 72% | +3.34 | +2.63 | +1309.76 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1041 | 69% | 723 | 68% | +1.65 | +1.14 | +1191.13 |
| Reversal | 1290 | 68% | 882 | 78% | +2.07 | +1.41 | +1824.75 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1618 | 69% | 1109 | 72% | +0.99 | +0.68 | +1101.77 |
| Inside-bar compression (X-1-?) | 713 | 70% | 496 | 76% | +3.86 | +2.68 | +1914.11 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 101 | 19% | 19 | 100% | +159.82 | +30.07 | +3036.65 |
| AMD | 71 | 79% | 56 | 84% | +0.35 | +0.28 | +19.65 |
| TLT | 64 | 67% | 43 | 79% | +0.33 | +0.22 | +14.02 |
| LTC-USD | 49 | 80% | 39 | 85% | +0.18 | +0.15 | +7.16 |
| BTC-USD | 56 | 82% | 46 | 78% | +0.18 | +0.14 | +8.06 |
| XRP-USD | 71 | 63% | 45 | 73% | +0.15 | +0.09 | +6.53 |
| SOL-USD | 60 | 75% | 45 | 76% | +0.12 | +0.09 | +5.24 |
| ETH-USD | 60 | 77% | 46 | 74% | +0.07 | +0.06 | +3.38 |
| DOGE-USD | 63 | 75% | 47 | 64% | +0.07 | +0.05 | +3.15 |
| HYPE-USD | 51 | 82% | 42 | 69% | +0.04 | +0.04 | +1.85 |
| XLK | 70 | 67% | 47 | 77% | +0.05 | +0.04 | +2.54 |
| EURUSD=X | 71 | 8% | 6 | 67% | +0.40 | +0.03 | +2.40 |
| SMH | 68 | 68% | 46 | 78% | +0.04 | +0.03 | +2.02 |
| META | 71 | 63% | 45 | 73% | +0.03 | +0.02 | +1.33 |
| XLU | 75 | 72% | 54 | 67% | +0.02 | +0.02 | +1.34 |
| NVDA | 75 | 63% | 47 | 74% | +0.01 | +0.01 | +0.66 |
| DIA | 78 | 85% | 66 | 80% | +0.01 | +0.01 | +0.69 |
| XLI | 76 | 74% | 56 | 82% | -0.02 | -0.01 | -0.89 |
| AMZN | 64 | 80% | 51 | 82% | -0.02 | -0.02 | -1.05 |
| QQQ | 68 | 76% | 52 | 65% | -0.03 | -0.02 | -1.42 |
| GC=F | 72 | 63% | 45 | 78% | -0.04 | -0.02 | -1.70 |
| XLP | 71 | 69% | 49 | 67% | -0.05 | -0.03 | -2.36 |
| MSFT | 62 | 77% | 48 | 79% | -0.05 | -0.04 | -2.18 |
| XLV | 75 | 72% | 54 | 69% | -0.09 | -0.07 | -5.09 |
| IWM | 74 | 65% | 48 | 69% | -0.11 | -0.07 | -5.17 |
| SPY | 55 | 73% | 40 | 68% | -0.10 | -0.07 | -3.99 |
| XLC | 65 | 80% | 52 | 77% | -0.09 | -0.07 | -4.85 |
| XLY | 66 | 79% | 52 | 77% | -0.13 | -0.10 | -6.53 |
| AAPL | 66 | 71% | 47 | 70% | -0.14 | -0.10 | -6.66 |
| XLF | 77 | 79% | 61 | 66% | -0.13 | -0.10 | -7.98 |
| XLE | 74 | 73% | 54 | 63% | -0.14 | -0.11 | -7.78 |
| GLD | 80 | 68% | 54 | 70% | -0.20 | -0.14 | -10.99 |
| TSLA | 65 | 75% | 49 | 71% | -0.23 | -0.17 | -11.09 |
| GOOGL | 67 | 81% | 54 | 57% | -0.39 | -0.31 | -21.06 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
