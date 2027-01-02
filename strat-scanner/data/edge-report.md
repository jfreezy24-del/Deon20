# Edge Report — live signal record

_Generated 2027-01-02_ · **2835** settled signals from 2026-08-17 to 2027-01-02 · 32 open, 43 pending (excluded)

Forward record of every signal published at confidence ≥ 50 on D/W/M structure across 35 symbols, resolved against daily bars. Out-of-sample by construction: each signal was enrolled when it was published, before its outcome existed. The trigger stays actionable for 1 bar(s) of its own timeframe and trades are held at most 6. Compare against `calibration.md`, which measures the same engine over history — a large gap between the two is a live-run problem, not a strategy one.

## Headline

- **69%** of published signals actually triggered (1958 of 2835) — the rest expired unfilled.
- Of those trades, **73%** reached target 1, 23% stopped out, 5% timed out.
- **Expectancy +1.52R per trade taken**, +1.05R per signal published.
- Promised **0.69R** to target 1 on average; delivered **+1.52R**.
- Trades ran **2.23R** in favour at best and **0.65R** against at worst; **2%** went on to extended magnitude.

## Does confidence mean anything?

The score is ordinal, not a probability — the only claim it makes is that a higher number is a better signal. So the test is whether the columns below go **up** as you read down.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 45–54 | 1338 | 65% | 875 | 79% | +1.43 | +0.94 | +1252.24 |
| 55–64 | 1167 | 71% | 828 | 69% | +2.07 | +1.47 | +1712.97 |
| 65–74 (High) | 297 | 77% | 229 | 62% | +0.06 | +0.04 | +13.36 |
| 75+ (High) | 33 | 79% | 26 | 62% | +0.19 | +0.15 | +5.05 |

Spearman rank correlation between confidence and realised R: **0.002** — **no relationship** — confidence is currently decoration; the score is not ranking anything.

## Which confidence terms are earning their weight?

Mean R per signal when a term fired versus when it did not. A term should lift results roughly in proportion to the points it awards. Flat or negative lift means the points are noise, and every score containing that term is wrong by that many points.

| Factor | Fired (n) | R/signal | Did not (n) | R/signal | Lift | Win% w/ vs w/o |
| --- | --- | --- | --- | --- | --- | --- |
| `compression` | 862 | +2.21 | 1973 | +0.55 | +1.67 | 75% vs 72% |
| `ftfc-aligned` | 616 | +2.12 | 2219 | +0.76 | +1.36 | 71% vs 73% |
| `ftfc-opposed` | 616 | +2.12 | 2219 | +0.76 | +1.36 | 71% vs 73% |
| `base` | 2835 | +1.05 | 0 | +0.00 | +1.05 | 73% vs 0% |
| `rr-poor` | 1965 | +1.22 | 870 | +0.67 | +0.55 | 84% vs 39% |
| `reversal-backed` | 1579 | +1.15 | 1256 | +0.93 | +0.21 | 78% vs 67% |
| `close-location` | 1541 | +1.12 | 1294 | +0.98 | +0.14 | 75% vs 69% |
| `rr-ok` | 802 | +0.72 | 2033 | +1.18 | -0.46 | 39% vs 82% |
| `rr-strong` | 68 | +0.05 | 2767 | +1.08 | -1.03 | 34% vs 74% |
| `volume` | 614 | +0.03 | 2221 | +1.34 | -1.31 | 67% vs 74% |
| `ftfc-full` | 2217 | +0.76 | 618 | +2.11 | -1.36 | 73% vs 71% |
| `in-force` | 1344 | -0.04 | 1491 | +2.04 | -2.08 | 74% vs 69% |

## By pattern

Which setups to keep taking, and which to stop.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2-2 Reversal | 749 | 74% | 551 | 78% | -0.07 | -0.05 | -39.93 |
| 2-2 Continuation | 746 | 68% | 505 | 63% | +1.14 | +0.77 | +576.73 |
| 2-1-2 Reversal | 343 | 69% | 237 | 72% | -0.01 | -0.01 | -2.20 |
| 2-1-2 Continuation | 310 | 72% | 223 | 76% | +2.69 | +1.94 | +600.12 |
| Rev Strat (1-2-2) Reversal | 207 | 57% | 118 | 83% | +0.04 | +0.02 | +5.12 |
| 3-2-2 Reversal | 144 | 58% | 84 | 81% | +6.45 | +3.76 | +541.40 |
| 3-1-2 Reversal | 138 | 65% | 90 | 81% | +14.52 | +9.47 | +1306.87 |
| 3-2 Continuation | 127 | 84% | 107 | 64% | -0.07 | -0.06 | -7.72 |
| 1-1-2 Continuation | 71 | 61% | 43 | 70% | +0.07 | +0.05 | +3.22 |

## By timeframe

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1743 | 66% | 1142 | 72% | -0.03 | -0.02 | -29.56 |
| W | 815 | 72% | 589 | 75% | +0.93 | +0.67 | +545.73 |
| M | 277 | 82% | 227 | 67% | +10.87 | +8.91 | +2467.45 |

## By timeframe continuity

FTFC is the single heaviest term in the model (24 points). This is where it is settled.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Full continuity | 2217 | 66% | 1470 | 73% | +1.14 | +0.76 | +1678.34 |
| Mixed | 616 | 79% | 488 | 71% | +2.67 | +2.12 | +1305.28 |
| Flat / unknown | 2 | 0% | 0 | — | — | +0.00 | +0.00 |

## Reversal vs continuation

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Continuation | 1254 | 70% | 878 | 67% | +1.34 | +0.93 | +1172.35 |
| Reversal | 1581 | 68% | 1080 | 78% | +1.68 | +1.15 | +1811.26 |

## Compression vs directional trigger

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Directional trigger bar | 1973 | 69% | 1365 | 72% | +0.79 | +0.55 | +1075.60 |
| Inside-bar compression (X-1-?) | 862 | 69% | 593 | 75% | +3.22 | +2.21 | +1908.02 |

## By symbol

Ordered by R per signal. Thin samples — read as a hint, not a verdict.

|  | n | Trig% | Trades | Win% | Avg R | R/signal | Total R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JUP-USD | 126 | 17% | 21 | 100% | +144.61 | +24.10 | +3036.89 |
| TLT | 77 | 66% | 51 | 82% | +0.34 | +0.23 | +17.47 |
| AMD | 86 | 79% | 68 | 79% | +0.24 | +0.19 | +16.22 |
| BTC-USD | 71 | 80% | 57 | 75% | +0.13 | +0.11 | +7.65 |
| LTC-USD | 64 | 78% | 50 | 78% | +0.13 | +0.10 | +6.30 |
| DOGE-USD | 73 | 77% | 56 | 66% | +0.08 | +0.06 | +4.38 |
| EURUSD=X | 93 | 11% | 10 | 40% | +0.55 | +0.06 | +5.49 |
| XRP-USD | 81 | 65% | 53 | 72% | +0.09 | +0.06 | +4.71 |
| SOL-USD | 69 | 74% | 51 | 73% | +0.05 | +0.04 | +2.78 |
| XLI | 91 | 76% | 69 | 86% | +0.05 | +0.03 | +3.18 |
| ETH-USD | 71 | 77% | 55 | 71% | +0.03 | +0.02 | +1.70 |
| HYPE-USD | 65 | 82% | 53 | 72% | +0.02 | +0.02 | +1.20 |
| XLU | 91 | 75% | 68 | 71% | +0.02 | +0.02 | +1.63 |
| META | 82 | 63% | 52 | 69% | +0.02 | +0.01 | +0.87 |
| DIA | 92 | 85% | 78 | 81% | +0.01 | +0.01 | +0.69 |
| XLP | 82 | 72% | 59 | 71% | -0.00 | -0.00 | -0.08 |
| SMH | 87 | 70% | 61 | 77% | -0.02 | -0.01 | -0.95 |
| AMZN | 80 | 78% | 62 | 79% | -0.03 | -0.02 | -1.81 |
| XLK | 87 | 74% | 64 | 72% | -0.03 | -0.02 | -2.02 |
| QQQ | 86 | 78% | 67 | 67% | -0.03 | -0.03 | -2.29 |
| NVDA | 90 | 64% | 58 | 71% | -0.05 | -0.03 | -2.80 |
| XLE | 94 | 71% | 67 | 69% | -0.05 | -0.04 | -3.67 |
| IWM | 85 | 68% | 58 | 72% | -0.08 | -0.06 | -4.70 |
| XLV | 89 | 73% | 65 | 68% | -0.08 | -0.06 | -4.94 |
| XLC | 80 | 76% | 61 | 77% | -0.08 | -0.06 | -4.84 |
| SPY | 73 | 75% | 55 | 69% | -0.08 | -0.06 | -4.61 |
| XLF | 95 | 78% | 74 | 69% | -0.08 | -0.06 | -6.02 |
| MSFT | 80 | 78% | 62 | 73% | -0.09 | -0.07 | -5.79 |
| XLY | 77 | 74% | 57 | 75% | -0.12 | -0.09 | -6.93 |
| AAPL | 86 | 71% | 61 | 67% | -0.17 | -0.12 | -10.46 |
| GLD | 92 | 68% | 63 | 65% | -0.25 | -0.17 | -15.84 |
| TSLA | 76 | 71% | 54 | 69% | -0.26 | -0.18 | -13.94 |
| GC=F | 85 | 64% | 54 | 72% | -0.31 | -0.20 | -16.93 |
| GOOGL | 79 | 81% | 64 | 63% | -0.30 | -0.24 | -18.93 |

---

_Exit policy: every trade is closed at target 1, filled at the level (or at the open on a gap). A bar containing both the stop and the target is scored as a stop, since OHLC cannot order the two. Costs and slippage beyond gap fills are not modelled, so real results are somewhat worse than these._
