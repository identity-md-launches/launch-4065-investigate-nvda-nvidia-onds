# Independent 90-day forecast: NVDA, ONDS, ORCL (handoff to the final reviewer)

Order: `{"format":"FIN/2","category":"stocks","ids":["NVDA","ONDS","ORCL"],"days":90,"language":"en"}`.
Compiled 2026-12-31, about 20:15–20:30 UTC. Research only: not personal advice, no trades.

This memo is evidence and dissent for the reviewer. It does not replace or edit `report.json`.

Labels: **[F]** fact from a linked source or computed from price data. **[S]** secondary report, not confirmed in a filing. **[I]** my inference or judgement.

## Answer

| id | Reference close, Dec 30 | Call | P(up) | P(beats QQQ) | Probability-weighted move | Confidence |
|---|---|---|---|---|---|---|
| NVDA | $136.67 | **up** | 54% | 51% | about +4.5% | low |
| ORCL | $113.42 | **flat** (no edge) | 48% | 43% | about +1% | low to moderate |
| ONDS | $4.89 | **down** | 42% | 40% | about −1% | low |

All probabilities are judgement [I], not model output. I agree with the direction of all three calls in `report.json`, but none is strong:

- **NVDA** is close to a coin flip against QQQ. The case for "up" is absolute, not relative.
- **ORCL** "flat" means upside and downside roughly cancel. It is *not* a forecast that the price stays put: a finish within ±10% is only about a 1-in-4 outcome.
- **ONDS** is more likely to fall than rise, but its large upside tail leaves the average outcome near zero. "Down" is a statement about odds, not evidence that a short position would pay.

Horizon: the regular close on 2027-03-30, 60 trading sessions after the reference close. Moves are price-only.

## 1. Base rates (computed from data)

60-session returns on dividend-adjusted closes, 2021-12-31 to 2026-12-30, from Yahoo Finance: [NVDA](https://finance.yahoo.com/quote/NVDA/history/), [ONDS](https://finance.yahoo.com/quote/ONDS/history/), [ORCL](https://finance.yahoo.com/quote/ORCL/history/), [QQQ](https://finance.yahoo.com/quote/QQQ/history/), [SPY](https://finance.yahoo.com/quote/SPY/history/). There are 1,194 overlapping windows but only about 20 independent ones.

| | Median | Up vs flat | Beat QQQ | 10th to 90th percentile | Within ±10% | Volatility 1y / 60d | Beta to QQQ (1y) | Last 63 sessions |
|---|---|---|---|---|---|---|---|---|
| NVDA | +9.8% | 67% | 59% | −21% to +54% | 31% | 53% / 84% | 1.62 | −40% |
| ORCL | +2.7% | 55% | 52% | −25% to +32% | 37% | 61% / 73% | 1.50 | −17% |
| ONDS | −9.5% | 43% | 41% | −50% to +147% | 13% | 97% / 99% | 2.08 | −33% |
| QQQ | +4.4% | 67% | n/a | −9% to +16% | 66% | 24% / 34% | 1.00 | −9% |
| SPY | +3.8% | 73% | 45% | −6% to +11% | 83% | 16% / 22% | 0.61 | −4% |

**Why I do not use the raw base rates.** NVDA's 67% comes from five years that contain most of the AI boom.

**When the stock already looked like this** (at least 40% below its one-year high and down at least 20% in 63 sessions; NVDA and ORCL since 2004, ONDS since 2021):

| | Days | Separate episodes | Median next 60 | Up | Beat QQQ |
|---|---|---|---|---|---|
| NVDA | 411 | 7 | +7.8% | 65% | 61% |
| ORCL | 109 | 2 | +1.0% | 54% | 34% |
| ONDS | 332 | 4 | +11.3% | 57% | 53% |

- **This flatters NVDA.** Measured from the *first* day of each of the seven episodes, returns were +53%, −24%, −16%, 0%, +10%, −4% and −8%. Only two were clear gains.
- **It cuts against my ONDS call.** Similar past slumps were followed by gains slightly more often than not. Four episodes is thin evidence, but it is why confidence is low.

**No-drift check [I].** With zero expected return and volatility near recent levels, the chance of finishing up is about 44% for NVDA and ORCL and 40% for ONDS, because high volatility pulls the median below the mean. My P(up) figures sit 10, 4 and 2 points above that. I could not get option-implied volatility, so these ranges rest on realised volatility.

## 2. Shared backdrop

- **[F]** The Fed raised rates to 4–4¼% on Dec 9 ([statement](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)). The [minutes](https://www.federalreserve.gov/monetarypolicy/fomcminutes20261209.htm) say equity losses were concentrated in technology, amid doubts about the pace of AI spending.
- **[S]** A prediction market put the odds of another hike in January at [79%](https://finance.biggo.com/news/cef99799-d798-4784-bb35-b27de5c76ecf) on Dec 15.
- **[S]** Forecasts for 2027 hyperscaler capex run from about $1.2T ([Morningstar](https://www.morningstar.com/markets/ai-investment-nearly-doubled-this-year-investors-are-bracing-slowdown-2027), which expects a slowdown) to [$1.6T](https://finance.yahoo.com/technology/ai/articles/1-6-trillion-hyperscaler-capex-142122704.html) (Morgan Stanley). The 2026 baselines differ, so these are not directly comparable.
- **[I]** All three are high-beta to the same factor. These are not three independent bets: a renewed AI selloff would probably hit all of them.

### Dated catalysts inside the window

| Date | Event | Status |
|---|---|---|
| Jan 1 | Export Controls Modernization Act takes effect; reported to bar Blackwell sales to China ([IBTimes](https://www.ibtimes.com.au/nvidia-shares-china-ai-chip-export-law-1882278), [Chip Dispatch](https://chipdispatch.com/articles/nvidia-sees-700b-revenue-year-as-china-sales-shut-off)) | [S] |
| Jan 26–27, Mar 16–17 | Fed meetings ([calendar](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)) | [F], tentative until confirmed |
| Late Jan to early Feb | Hyperscaler results and 2027 capex guidance | [I], usual pattern |
| About Feb 24 | NVDA Q4 results ([Wall Street Horizon](https://www.wallstreethorizon.com/nvidia-earnings-calendar)) | [S], unconfirmed |
| By about Mar 1 | ONDS 10-K, *if* it has become a large accelerated filer (section 5) | [I] |
| About Mar 9–11 | ORCL Q3 results; last year's were [Mar 10](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1341439&type=8-K) | [I], precedent only |

## 3. NVDA: up, low confidence

**Facts**
- Q3 revenue was $115.8B, up 103%. Q4 guidance is $130B ±3% with gross margin of 71–72%, no China data-center compute, and an extra week ([release](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm)).
- $227.3B of buyback authorization remained at quarter end; $28.1B was returned in Q3 (same release).
- The CEO [resigned on Nov 11](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000082/nvda-20261111.htm) over [conduct and conflict-of-interest violations](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000100/nvda-20261207.htm) and was [reinstated on Nov 22](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000090/nvda-20261122.htm).
- The [10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm), filed late on Dec 9, reports material weaknesses and withdraws reliance on earlier *controls* conclusions. It says no misstatement resulted. The board's investigation continues and includes export-control compliance. The SEC, Justice, Commerce and several states are also investigating.
- [S] Management guided to [about 75% revenue growth in fiscal 2028](https://investinglive.com/stocks/nvidia-sees-75-revenue-growth-next-year-as-kress-points-to-2-5-trillion-backlog/) on the Nov 17 call.

| Case | Weight | Range at horizon | Move | What it looks like |
|---|---|---|---|---|
| Bull | 30% | $170–195 | +24% to +43% | Hyperscalers raise 2027 capex; Q4 beats; the 75% guide is repeated; no new findings |
| Base | 40% | $128–155 | −6% to +13% | Results in line; rate and legal worries cap the multiple |
| Bear | 30% | $92–118 | −33% to −14% | Capex cut, export charges, or a wider investigation |

Using range midpoints, weighted upside is +11.5 points against −7.0 of downside, a ratio of about 1.6.

**Contrary evidence.** This is the strongest of the three cases, so I tested it hardest:
1. **The guide is weaker than it looks.** $130B over 14 weeks is $9.29B a week, against $8.91B in Q3. That is +4% sequentially, not the headline +12%. [computed]
2. **The low P/E is flattered.** Trailing GAAP EPS is $9.31, or 14.7x. Nine-month pre-tax income includes $25.5B of equity-investment gains; removing them after tax gives about 16x. Still low, but less so. [computed]
3. **Commitments are large.** Supply and capacity commitments are $390B, and NVIDIA guarantees some customers' data-center obligations (10-Q). If demand slips, these amplify the damage. [I]
4. **Cheap can mean peak earnings.** The market may be right that fiscal 2028 estimates are too high. [I]

**What flips the call**
- *To flat or down:* two or more of the largest cloud customers cut 2027 capex; Q4 revenue at or below $126.1B; the ~75% guide lowered or dropped; or any restatement or export-control charge.
- *To higher conviction:* the investigation closes without new findings and the fiscal 2028 guide is repeated.

## 4. ORCL: flat, meaning no edge

**Facts**
- Q2 revenue was $22.1B, up 38%; cloud infrastructure rose 146%. Q3 guidance is 36–40% growth in USD. Fiscal 2027 revenue above $90B was reaffirmed ([release](https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm)).
- Q2 free cash flow was −$24.4B. Oracle guides to about −$5B for the second half and positive free cash flow in the second half of fiscal 2028 (same release).
- Contracted backlog was $638B, against $664B a quarter earlier. About 15% converts to revenue within 12 months. Another $263B of leases, mostly data centers, are not yet on the balance sheet ([10-Q](https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm)).
- $134.9B of notes and long-term borrowings had a fair value of $105.5B, or 78 cents on the dollar. November's notes carried coupons of 7.00% to 8.65% (10-Q). Low coupons on older bonds explain part of that discount.
- Oracle raised $29.8B of common equity in six months. The Q2 offering of 86.2M shares brought in about $115 a share net [computed], slightly above today's price.

**Secondary reports [S]**
- S&P rates Oracle BBB−, one notch above junk, with a [stable outlook](https://finance.yahoo.com/markets/stocks/articles/oracles-credit-risk-nears-18-151000986.html) as of July. Moody's is Baa2 with a [negative outlook](https://edgeconsultancykw.com/oracle-10bn-notes-rated-fitch-bbb-moodys-baa2-sp-bbb-minus/).
- OpenAI reportedly [missed its Q4 targets](https://finance.yahoo.com/markets/stocks/articles/oracle-stock-openais-reported-miss-204952233.html). Its Oracle contract is reported at about $300B, which would be [nearly half the backlog](https://tickeron.com/blogs/oracle-orcl-is-down-66-from-its-high-and-the-debate-now-turns-on-leverage-80151/). I found no report of a missed payment.
- The CFO reportedly blamed the backlog drop on conversion to revenue and [contracts removed under a US rule](https://everymegawatt.com/oracle-q2-fy27-earnings-rpo-638b-fcf-burn). The split was not disclosed.

| Case | Weight | Range at horizon | Move | What it looks like |
|---|---|---|---|---|
| Bull | 27% | $140–165 | +23% to +45% | OpenAI funding secured; March cash flow on plan; credit spreads tighten |
| Base | 40% | $100–128 | −12% to +13% | Strong growth, unresolved funding doubts |
| Bear | 33% | $72–95 | −37% to −16% | OpenAI renegotiates, a downgrade to junk, or more equity |

Weighted upside is +9.5 points against −8.7, a ratio of about 1.1. The dividend (record date Jan 8, $0.50) adds about 0.4% and is excluded.

**Contrary evidence**
- *For up:* results beat, second-half cash burn is guided sharply lower, and the $20B at-the-market programme and the offering are both complete.
- *For down:* the credit market is pricing more stress than the income statement shows, and ORCL beat QQQ in only 34% of similar past setups.

**What flips the call**
- *To up:* a March report on track for the −$5B second-half cash-flow guide, with stable backlog and no new equity.
- *To down:* any cut below BBB−, a changed or delayed OpenAI contract, or fiscal 2027 revenue guidance below $90B.

## 5. ONDS: down, low confidence

**Facts**
- Q3 revenue was $167.5M, but pro forma organic growth was 64%, not the 16-fold headline. Gross margin fell to 21.8% from 43.1% in Q2. Adjusted EBITDA loss widened to $59.7M from $46.2M. Backlog was $835M ([release](https://www.sec.gov/Archives/edgar/data/1646188/000119312526457088/onds-ex99_1.htm)).
- Targets: Q4 revenue above $250M, 2027 revenue of at least $1.1B, company-wide adjusted EBITDA profit by Q3 2027 (same release).
- Operations used $278M of cash in nine months, about $141M of it in Q3. Cash, restricted cash and short-term investments were $820M ([10-Q](https://www.sec.gov/Archives/edgar/data/1646188/000119312526458517/onds-20260930.htm)).
- Shares outstanding rose 61% in a year, from 368.5M to 591.4M (Nov 10, 2025 to Nov 10, 2026). Another [5.0M were issued on Dec 9](https://www.sec.gov/Archives/edgar/data/1646188/000121390026127885/ea0314774-8k_ondas.htm).
- [S] The Army counter-drone award has a $500M ceiling, but the [first order was $865,716](https://www.sofx.com/ondas-unit-dzyne-lands-army-counter-drone-contract-worth-up-to-500-million/).
- [S] About [42% of the float was sold short](https://www.s3partners.com/articles/ondas-huge-short-interest-crowds-onds) at Aug 31. Search summaries suggest a similar level in November, but I could not open those pages and found no December figure.

| Case | Weight | Range at horizon | Move | What it looks like |
|---|---|---|---|---|
| Bull | 23% | $6.75–9.50 | +38% to +94% | Q4 beats $250M, margins recover, shorts cover |
| Base | 37% | $4.00–5.60 | −18% to +15% | Target met, still loss-making |
| Bear | 40% | $2.30–3.60 | −53% to −26% | Q4 miss, goodwill write-down, or a new raise |

Weighted upside is +15.2 points against −16.6, a ratio of about 0.9.

**Contrary evidence**
- **Funding is not urgent.** $820M covers nearly six quarters at the Q3 operating burn, before acquisitions. [computed]
- **It is not expensive if the target is met.** Market value of about $2.9B less cash is about 1.9x the 2027 revenue target, before warrants and earn-outs. [computed]
- **Heavy short interest cuts both ways.** It makes sharp rallies likely. The stock is up 13.5% over the last 20 sessions.

**What flips the call**
- *To flat or up:* Q4 revenue above $250M *and* adjusted gross margin back above about 40% (34.8% in Q3), with no new equity raise. A January pre-announcement is possible; there was a results 8-K on Jan 16, 2026.
- *To higher conviction down:* a Q4 miss, a raise near current prices, or an impairment of the $1.5B of goodwill. The annual test date is Dec 31.

## 6. Costs

Assumed round-trip trading cost: NVDA 0.05%, ORCL 0.10%, ONDS 0.50% [I]. Cash at about 4.1% earns roughly 1.0% over 90 days.

| | Weighted move | After trading cost and cash return |
|---|---|---|
| NVDA | +4.5% | +3.5% |
| ORCL | +0.8% | −0.3% |
| ONDS | −1.3% | −2.9% (as a holder) |

A short position in ONDS would also pay a borrow fee, which I did not find. The −1.3% expected move is too small to assume it would be covered.

## 7. Dissent on `report.json`, for the reviewer

1. **ONDS warrant liability is misread.** The report cites the $919M liability as pointing to "ongoing dilution". It is a non-cash model value. The 121.6M January 2026 warrants have a [$28 strike](https://www.sec.gov/Archives/edgar/data/1646188/000119312526458517/onds-20260930.htm), far above $4.89. The liability *shrank* in Q3, producing a $125.1M gain. The better dilution evidence is the 61% rise in share count.
2. **ONDS December issuance was small.** The Dec 9 shares paid for an acquisition and were about 0.8% of the total. The Nov 18 filing covered resale of 6,292 existing shares. "Repeated" filings overstate the recent dilution.
3. **ONDS report date may be earlier than ~Mar 23.** At about $8 a share in June, its public float was probably far above the $700M large-accelerated threshold, which would make the 10-K due about Mar 1. [I] EDGAR still shows the older non-accelerated status, so please check.
4. **NVDA's CEO episode is confirmed.** The README says it rests on one news article. The 8-Ks and 10-Q linked in section 3 confirm it.
5. **NVDA's trigger is too loose.** Revenue below $126.1B would be a miss even with an extra week. Capex cuts or a lowered fiscal 2028 guide would show up sooner.
6. **A formally late NVDA 10-K cannot be the trigger.** The fiscal year ends Jan 31, so the 60-day deadline falls around Apr 1, after the horizon. [I]
7. **ORCL needs its cash-flow evidence.** The README says free cash flow was not pulled. The −$24.4B quarter, $263B of leases and the debt discount in section 4 are the core of the bear case.
8. **"Flat" should be defined.** Say it means no directional edge, not a narrow expected range.

## 8. Uncertainty and open questions

- **Not found:** option-implied ranges, ONDS borrow cost and current short interest, OpenAI's exact share of Oracle's backlog, how much backlog was cancelled, and any timetable for NVIDIA's investigation.
- **Not checked against primary sources:** the export law's text, the NVDA call transcript, the OpenAI reports, agency rating documents and the ONDS Army order. Several come from aggregators or search summaries.
- **ONDS October 2025 warrants:** I did not establish their strike price. Point 1 in section 7 relies on the January 2026 series only.
- **Reference price:** Dec 31 was still trading. At about 20:15 UTC the prices were $134.91, $4.73 and $110.63, all below the reference used here.
- **Judgement:** scenario weights and ranges are mine. A shift of 5 points from bull to bear would cut NVDA's weighted move to about +1.7%, so the "up" call is not robust to modest disagreement.
