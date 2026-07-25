# Doing Phase (Real Run) — Period 0 Baseline — Monkey Shoulder (Industry 1, Company 4)

> Parsed from `ManagementReport_Period0.xml`, `MarketResearchReport_Period0.xml`, and
> `DecisionsReport_Period0.xml`. This is the **real, scored simulation's** opening state —
> confirmed fresh (all companies identical), not a continuation of the mock phase.

## 🚨 Most actionable finding: raw material prices jump ~20% for Period 1
Purchasing market research (P0) flags a **severe shortage across ALL FOUR raw materials**
(Aurit, Bekat, Calot, Dimut) — expect **+20% purchase price for orders placed in Period 1**.
Also: **Alesa bought-in price +7% for Period 1 orders.** No new info on Bordo/Carti bought-in.
**This should directly shape our Period 1 purchasing decision** — e.g. consider whether to
front-load normal orders now (too late — P0 decisions are locked) or size Period 1 orders
knowing the higher cost, and re-check if urgent/rush ordering makes sense as an alternative.

## FX fixing precedent already set at P0 (answers the "look up P0 FX" action item)
Period 0 decision: **Exchange rate fixing = Germany: no (correct, home currency) · USA: yes ·
China: yes · India: yes.** All three export markets were forward-fixed from the start. Worth
deciding explicitly for Period 1 whether to continue this blanket approach or revisit given
each market's outlook (per professor's Phase-1 feedback: consider outlook, don't default to
always-hedge) — especially since China has explicit revaluation-pressure commentary and India
has infrastructure-driven growth uncertainty.

## Confirmed: real tax mechanics
Gross profit **1,037,823 EUR** → tax **−415,129 EUR** → net profit **622,694 EUR**. That's
**exactly 40.00%** — confirms the tax rate flagged on the professor's slide. Model 40% tax on
any positive gross profit going forward.

## Company snapshot (Period 0 close)
| Metric | Value |
|---|---|
| Cash at period end | 7,923,421 EUR |
| Overdraft granted (short-term liability) | 7,450,302 EUR |
| Long-term liabilities | 37,000,000 EUR |
| Liabilities-to-equity ratio | **107.50%** |
| Profit/Loss (pre-tax) | +1,037,823 EUR |
| Net profit (after 40% tax) | +622,694 EUR |
| Dividend | 2% |
| Machine capacity | 160 machines (single shift, "Single shift." message confirmed) |
| Total personnel | 327 (320 fully trained + 7 newly appointed, training this period) |
| Lean management accumulated | 450,000 EUR (throughput still 40 days single-shift / 25 days double-shift — no lean-driven improvement visible yet beyond the baseline) |
| Deliverable part of production | 33.33% (base — matches (60−40)/60 from the manual's formula) |
| Weighted Balanced Scorecard score | **6.25 / 10** |

## Product & market snapshot (Period 0 — everyone identical, symmetric start)
All companies (Benchmark, Top Notch, Maverick, us) opened with **identical** product policy,
prices, comms, sales-branch budgets, training, image (100 flat), quality (100 flat), and an
exact **25% market share split** in every product × market cell. This confirms Period 0 truly
is a clean, symmetric baseline — first real divergence will show up from Period 1 decisions.

### Prices (CU) — Period 0, same across all 4 companies
| Product | Germany | USA | China | India |
|---|---|---|---|---|
| Alesa | 150 | 175 | 1,185 | 16,469 |
| Bordo | 210 | 245 | 1,652 | 23,096 |
| Carti | 270 | 315 | 2,155 | 29,532 |

### Base production parameters (Doing Phase's own List of Parameters — differ from Learning Phase sample!)
| Product | Base production time | Base rejection rate | Bought-in base price |
|---|---|---|---|
| Alesa | **40.00 min/unit** | **4.00%** | 100.00 EUR/unit |
| Bordo | **18.00 min/unit** | **8.00%** | 120.00 EUR/unit |
| Carti | **36.00 min/unit** | **10.00%** | 170.00 EUR/unit |

> ⚠️ These differ from the Learning Phase manual's illustrative sample (Alesa 45min/5%,
> Bordo 20min/10%) — the Doing Phase has its own real parameter set. Use **these** numbers
> going forward, not the Learning Phase sample ones.

### Raw materials (Doing Phase opening prices — confirms manual's stated values)
| Material | Price (EUR/unit) | Initial stock (units) | Used for |
|---|---|---|---|
| Aurit | 10.00 | 18,000 | Alesa |
| Bekat | 20.00 | 30,000 | Alesa? / Bordo (need BOM confirmation) |
| Calot | 22.00 | 35,000 | Bordo |
| **Dimut (new)** | 30.00 | 8,000 | **Carti** |

Combined raw material final stock at P0 close: 46,550 + 8,350 + 6,000 + 3,500 = **64,400
units** — well under the 200,000-unit storage cap, no overflow cost yet.

### Planned production vs. demand (Period 0)
| Product | Planned production | Total demand (4 markets) | Fully met? |
|---|---|---|---|
| Alesa | 57,150 | 53,000 | Yes — 0 backlog, 0 unfilled orders anywhere |
| Bordo | 100,000 | 94,000 | Yes |
| Carti | 14,500 | 14,500 | Yes |

**No stockouts at all in Period 0** — adherence to delivery dates = 100 everywhere, image held
at 100 everywhere. Clean baseline to build from.

## Type 4 economic commentary (Period 0, forward-looking — distinct from the manual's retrospective narrative)
- **Germany:** "Worst days of the crisis are behind. Green shoots of a revival are expected." — more optimistic than the manual's "surprising nonchalance" framing.
- **U.S.A.:** "Policy makers struggling to kick-start the economy... prospects of growth seem nebulous." — cautious/uncertain.
- **China:** "Competition among provinces to invest in new capacity... drive growth on a scale unmatched in the rest of the world." — bullish.
- **India:** "Further opening of the insurance and retail sectors likely to expand the economy, but perhaps not as much as China." — positive but tempered.

## Balanced Scorecard detail (Period 0 — this period's values ARE the calibration base for most metrics)
| Perspective | Metric | Weight | Value | Base | Score |
|---|---|---|---|---|---|
| Financial | Profit before tax | 10 | 1,037,823 | 1,037,823 | 5 |
| Financial | Debt-equity ratio | 10 | 107.50% | 100.00 | 9 |
| Financial | Dividend | 5 | 2% | 2% | 8 |
| Customer | Market share (sales) | 10 | 25.00% | 25.00% | 6 |
| Customer | Image | 8 | 100.00 | 100.00 | 5 |
| Customer | Adherence to delivery dates | 7 | 100.00 | 100.00 | 10 |
| Internal | Deliverable part of production | 10 | 33.33% | 33.33% | 6 |
| Internal | Rejection rate (blended) | 10 | 7.33% | 7.33% | 4 |
| Internal | Product quality | 10 | 100.00 | 100.00 | 6 |
| Internal | Production time (blended) | 5 | 31.33 | 31.33 | 7 |
| Learning | Turnover of personnel | 10 | 2% | 2% | 6 |
| Learning | Training of personnel | 5 | 595,000 | 595,000 | 4 |
| **Weighted average** | | | | | **6.25** |

> Note: unlike the mock phase (where "base" was sometimes a target that diverged sharply from
> actual, e.g. profit base −2.5M vs our actual −5.4M), at P0 here **value = base for almost
> every metric except debt-equity ratio** — meaning P0 itself was used to calibrate the
> baseline/target values for the rest of the simulation. Track how "base" evolves vs "value"
> from Period 1 onward — that gap is effectively how the game scores our decisions.

## Decisions that were "live" at Period 0 (context — these were pre-set, not chosen by us)
| Lever | Value |
|---|---|
| Lean management | 90,000 EUR |
| Dividend | 2% |
| Product policy | Alesa 50,000 · Bordo 200,000 · Carti 300,000 EUR |
| Communication (Alesa) | 240,000 / 275,318 / 1,508,393 / 21,013,283 |
| Communication (Bordo) | 250,000 / 288,429 / 1,185,166 / 16,469,870 |
| Communication (Carti) | 60,000 / 78,662 / 395,055 / 5,442,630 |
| Sales branch budget | 512,000 / 533,222 / 4,022,459 / 53,195,603 |
| Training of sales personnel | 85,000 / 109,253 / 502,798 / 6,625,810 |
| Market research | Types 1–4, all purchased |
| Raw material orders (for Period 1) | Aurit 130,000 · Bekat 280,000 · Calot 230,000 · Dimut 20,000 |
| Bought-in goods orders (for Period 1) | Alesa 5,000 · Bordo 5,000 · Carti 0 |
| Planned production | Alesa 57,150 · Bordo 100,000 · Carti 14,500 (priority 1/2/3) |
| TQM | 160,000 EUR |
| Production technology | 400,000 EUR |
| Personnel appointed | 7 |
| Training of personnel | 115,000 EUR |
| 2nd shift starting Period 1? | No |
| Factoring | No, all 4 markets |
| Exchange rate fixing | Germany no / USA yes / China yes / India yes |
| Long-term loan applied | 0 |

## Open items now resolved
- ✅ P0 FX decision confirmed (see above) — informs our Period 1 FX call.
- ✅ Real Doing Phase production times, rejection rates, and raw material/bought-in prices confirmed.
- ✅ Real tax rate confirmed at 40%.

## Still open
- [ ] Exact bill of materials per product (units of Aurit/Bekat/Calot/Dimut per unit of Alesa/Bordo/Carti) — inferable roughly from "used in production" ÷ "quantity produced" but official List of Parameters would confirm.
- [ ] Storage rebate/surcharge thresholds for "standard quantity" purchasing — not yet seen in a report.
- [ ] Machine capacity economics (cost per machine, min machines) — not yet in a Doing Phase document.
