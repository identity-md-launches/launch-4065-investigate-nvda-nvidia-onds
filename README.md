# FIN/2 stock research: NVDA, ONDS, ORCL (90-day horizon)

Deliverable: `report.json` (order `{"format":"FIN/2","category":"stocks","ids":["NVDA","ONDS","ORCL"],"days":90,"language":"en"}`).
Research was compiled on 2026-12-31, roughly 20:10 UTC, while the Dec 31 regular session was still open.
This is research only. It is not personal advice, a trade instruction or a guarantee.

## Question
For each exact listed security, is upside, a neutral case or downside best supported over the next 90 days, given evidence from cleared, time-stamped sources?

## Identity checks (facts)
| id | issuer | venue | class / currency | SEC CIK |
|---|---|---|---|---|
| NVDA | NVIDIA Corporation | Nasdaq Global Select | common stock, USD | 1045810 |
| ONDS | Ondas Inc. | Nasdaq Capital Market | common stock, USD | 1646188 |
| ORCL | Oracle Corporation | NYSE | common stock, USD (not the ORCL-PD listing) | 1341439 |

Sources: SEC EDGAR submissions (tickers and exchanges), Yahoo chart metadata (exchange, currency, EQUITY), and CNBC quote (subType "Common Stock").

## Prices (facts)
- Reference = last *completed* regular close, Wed 2026-12-30 16:00 ET (21:00Z). Dec 31 was still trading when the data was collected, so it was not used.
- Two independent domains agree exactly: Yahoo Finance daily close and CNBC `previous_day_closing`, both read during the Dec 31 session.
  NVDA 136.67, ONDS 4.89, ORCL 113.42 USD.
- Target = final regular close on 2027-03-30 (observed date + 90 days), a Tuesday trading day. US daylight saving time starts 2027-03-14, so that close is 20:00Z.
- Splits: none found within the window. The 52-week figures used are as reported by the vendors (split-adjusted).
- Dividends: prices are not adjusted for dividends.
  - NVDA: $0.25 quarterly, ex-date 2026-12-02, already past.
  - ORCL: $0.50 quarterly, record date 2027-01-08, inside the window, so the price-only target ignores roughly a 0.4% payout.
  - ONDS: none.

## Metrics (facts, from SEC XBRL for the latest 10-Q; the math was checked)
| id | quarter | revenue | YoY | GAAP operating margin |
|---|---|---|---|---|
| NVDA | Q3 FY27 (to 2026-10-25) | $115.844B | +103.2% | 66.9% |
| ORCL | Q2 FY27 (to 2026-11-30) | $22.089B | +37.6% | 33.6% |
| ONDS | Q3 2026 (to 2026-09-30) | $167.489M | +1558.6% | -113.1% |

## Reported results vs guidance vs consensus
- NVDA guidance (8-K, 2026-11-17): Q4 FY27 revenue of $130.0B ±3%, gross margin 71-72%, and no China data-center compute assumed. No consensus figure was verified.
- ORCL: reported adjusted EPS $2.04 vs LSEG consensus $1.89, and revenue $22.1B vs $21.32B consensus (CNBC, 2026-12-15). Guidance: revenue growth of 36-40% next quarter and FY27 revenue above $90B.
- ONDS: the $835M backlog and $1.1B 2027 revenue target are reported by 24/7 Wall St. and were not verified against filings.

## Inferences (judgement, not facts)
- NVDA BUY/up: multiples compressed hard (CNBC trailing P/E about 14.5) while results and guidance kept growing. The selloff looks driven by policy and governance worries, and the report expected around Feb 23 is a catalyst inside the window.
- ORCL HOLD/flat: strong execution is balanced by leverage (CNBC debt/equity about 179%) and concentration in OpenAI. The evidence points both ways, so the neutral call rests on that balance, not on missing data.
- ONDS SELL/down: deep operating losses, frequent Item 3.02 equity issuance on EDGAR, and a weak drone-sector tape.

## Uncertainty and unanswered questions
- Free cash flow, capex and net-debt figures were not pulled from the filings. Peer comparisons are limited to price moves quoted in the news (AVAV, RCAT, INTC, AVGO, AMD).
- The reasons for NVDA's drawdown (CEO "reinstatement", congressional scrutiny) come from a single Yahoo Finance article and are not independently confirmed.
- ONDS's warrant liability and dilution figures come from secondary coverage. How much of the operating loss is non-cash was not checked.
- Earnings dates are vendor estimates (CNBC "est").
- An independent reviewer has not checked these calls. A structurally valid file shows the output is well formed, not that the research is correct.
