# iBizSim BM 6 — Simulation Cheat-Sheet

> Distilled from `User_manual_learning_phase V2502.pdf` and `faq.pdf`. This is our
> quick-reference for the mechanics and the "expert opinion" benchmarks the manual
> gives us. Numbers marked **[P]** must be confirmed against the actual **List of
> Parameters** file each round (they can change period to period).
>
> ⚠️ **This is the base ruleset (Learning/mock phase). The real, scored "Doing Phase" changes
> several of these rules — read §0 below FIRST, every round, before applying anything else in
> this document.** Full detail: `PreReads_and_Sim_Instructions/Doing_Phase/`.

---

## 0. DOING PHASE DELTAS — read this first, every round

These override or add to the base rules below. Source: `Doing_Phase/User_Manual_Doing_Phase_Changes.md`,
`Doing_Phase/Environment_Updates_Slide.md`, `Mock_Phase_Learnings/professor_observations/Observations_Phase1.md`.

| Area | What changed vs. the base rules in this doc |
|---|---|
| **Products** | **Three now, not two.** Alesa is **degenerating** in Germany/USA (−50% volume) and China/India (−30%), being re-launched, and is now **more price-sensitive**. Bordo is still growing but **slower** than before, with loyalty now built in **all** markets. **Carti is new** — no substitution with Alesa/Bordo, market size ≈40–60% of current Alesa sales, needs its own raw material **Dimut** (opening value €30/unit). |
| **Stockout penalty** | **Much harsher.** Customers no longer wait — **50% of any unfulfilled order cancels immediately**, not a soft "may wait / may cancel / competitor absorbs" outcome. Treat "never stock out" as the single highest-priority guardrail now. |
| **Raw material storage** | **New 200,000-unit combined cap** across all raw materials. Exceeding it at period-end triggers automatic rented-storage costs. Don't over-order "just in case" anymore. |
| **Purchasing pricing** | Suppliers now quote **standard price for standard quantity** — order **below** it costs a **surcharge**, order **above certain levels** earns a **rebate**. Normal and urgent orders are evaluated **separately**. |
| **Tax** | Real tax now applies, **~40%**, tax shield reduced — confirm exact mechanics once the Doing Phase List of Parameters arrives. Don't assume "tax = 0" like the mock phase's loss-driven period. |
| **Vacation** | **3-week production shutdown in Period 3** (15 working days). Only production stops; deliverable part of Period-3 production drops substantially. Build stock/WIP ahead of this. |
| **FX** | Real Doing Phase rates are a **completely fresh regime** (see `Doing_Phase/FX_Commentary_Period1.md`) — don't reuse any mock-phase FX intuition. Expect a standalone FX advisory doc most periods; archive each one. |
| **Dividends** | Professor's explicit guidance: **no dividends while running a loss**, especially in the first couple of rounds. |
| **Process discipline** | Professor's explicit guidance: **maker-checker on every decision entry** before submitting (an actual team missed India's sales-branch budget entirely and got zero sales there); **build a P&L + liquidity projection before submitting**, not after seeing results; **net backlog against inventory + WIP before sizing new production** — don't over-produce just because of the deliverable-part fraction; **capacity fixes (manpower, machines, bought-in goods) all need ≥1 period lead time** — none of them patch a same-period shortfall. |

---

## 1. The world in one paragraph
We run a company based in **Germany**. We manufacture two durable consumer goods —
**Alesa** and **Bordo** — and sell them in **4 markets: Germany (EUR), U.S.A. (USD),
China (CNY), India (INR)**. Books are in EUR. Several competitor companies share our
"world" (same market pool). Each period = **1 quarter = 60 working days**; 4 periods = 1
financial year. We submit decisions at the start of each period; results come back as a
**Management Report**.

**Two goals (per the owners):** (1) improve market position, (2) achieve satisfactory
profitability — while staying solvent for the long term.

---

## 2. Products & Bill of Materials
| Product | Raw materials per unit | Base production time | Base rejection rate | Character |
|---|---|---|---|---|
| **Alesa** | 3 Aurit + 1 Bekat | **45 min/unit** | **5%** | Mature; **declining** in Germany & USA (replacement only, decaying), mature/steady in China & India |
| **Bordo** | 2 Bekat + 2 Calot | **20 min/unit** | **10%** | High-tech, premium; **growing**, especially China & India |

- Raw materials: **Aurit, Bekat, Calot**. No market to resell surplus raw material — over-ordering = permanent carrying cost. Plan procurement to the product mix.
- Both can also be **bought-in** as finished goods (equal quality) to relieve production.
- No substitution between Alesa and Bordo.

### Opening cost structure (Period 0 sample — confirm each round)
| | Alesa | Bordo |
|---|---|---|
| Production cost **before** rejects | 114.00 EUR/unit | 122.00 EUR/unit |
| Production cost **after** rejects | **120.00 EUR/unit** | **135.56 EUR/unit** |

---

## 3. Capacity (opening baseline — Period 0)
- **175 machines**, **350 workers**, ratio **2 workers/machine**.
- Machine capacity: **8 mh/day** single shift · **10 mh/day** with overtime · **16 mh/day** double shift.
- Total available: **84,000 machine hours/period** (175 × 8 × 60).
- Sample opening plan uses it all: Alesa 96,000 units (72,000 mh) + Bordo 36,000 units (12,000 mh) = 84,000 mh.

**Capacity formula:** `machine hours needed = Σ (units × prod-time-min / 60)`. Compare to
available mh. Bottleneck can be **machines** OR **trained workers** — whichever is short.

### Ways to flex capacity
| Lever | Effect timing | Notes |
|---|---|---|
| **Overtime** | **Immediate** | Max +2 mh/day (→10 mh/day). Only in single-shift. Max **2 consecutive periods**, then 1 period off. Raises production wages (overtime surcharge **[P]**). |
| **Second shift** | **Next period** (1 period prep) | Doubles capacity (16 mh/day) but requires **doubling personnel** (hire+train) and raises fixed costs & depreciation (faster wear). Cannot combine with overtime. |
| **Buy machines** | **Next period** (1 period delivery) | Whole machines only; pay on delivery. |
| **Sell machines** | **Immediate** | Proceeds usually < book value; loss hits P&L same period. Can't go below minimum machines **[P]**. |
| **Hire workers** | Productive **next period** | New hires train for 1 period at full pay, no output. Hiring fee per head **[P]**. |
| **Dismiss workers** | **Next period** | Notice this period, effective next; severance pay. Frequent dismissals → future hiring gets harder (reputation). |

Natural attrition reduces the labor pool each period. Only **trained** workers produce.
If labor < what machines need, machines sit idle.

---

## 4. Throughput & "deliverable part"
- Not all production ships the same period. `Deliverable part = (period days − total throughput time) / period days`.
- Period 0: throughput ≈ 32 days + 8 transport/storage = **40 days** → deliverable = (60−40)/60 = **33.33%**.
- Remaining production becomes **Work-in-Progress (WIP)**, sellable next period.
- **Lean management** can cut throughput to ~15 days (+8) = **23 days total** → deliverable ≈ (60−23)/60 = **61.7%** → much more of current production is sellable now, less cash tied in stock.

**Shippable this period from central store = opening stock + deliverable part of this period's production + bought-in goods delivered this period.**

---

## 5. Demand drivers (what moves the top line)
Demand = f(our decisions, competitors' decisions, general economy, market-specific factors, **image**). Loyalty accrues to the **market leader** — leading compounds; falling behind costs extra marketing just to recover.

| Lever | Affects | Key rule / benchmark |
|---|---|---|
| **Price** | Demand | Too low → doubts on quality; too high w/o justification → switch to competitors. Relative to competitors' prices. |
| **Communication** (adv + promo) | Demand | Per product × per market. **Recall/fading:** spend carries over on a decaying basis (fade rate **[P]**). Demand tracks **accumulated value** (opening accumulated + this period's spend), i.e. "share of voice", not just this period's budget. **Diminishing returns above ~8% of previous period's turnover.** |
| **Product policy** | Demand | Raises demand in proportion to how far we **exceed competitors**. Expert cap: **up to +15%** demand. |
| **Product quality** (via TQM) | Demand | Expert cap: **up to +15%** quality improvement. |
| **Image** | Demand | Starts at **100**, computed per market per period. Good image ↑ demand; poor image ↓ demand. |

### Image drivers (indirect demand)
| Lever | Rule |
|---|---|
| **Punctual delivery** | Taken for granted; failing to deliver **damages image next period** in proportion to unmet demand. |
| **Sales-personnel training (key accounts)** | Image change **up to ±5%** vs competition. |
| **Price continuity** | Erratic prices annoy customers → image down. |
| **Dividend payment** | Payouts up to a level **improve image** (but drain capital/credit line; excessive payouts can draw criticism). |

**Inability to deliver** → customers either wait (demand rolls to next period), or cancel, and competitors soak up unmet demand in proportion to their sales — **plus image damage next period.** Avoid stockouts.

---

## 6. Cost-reduction / efficiency levers
| Lever | Effect | Benchmark |
|---|---|---|
| **Lean management** | ↓ throughput time (→ less stock, faster to market) **and** ↓ fixed overheads | Experts: **up to 25% fixed-cost reduction**; throughput to ~15 days |
| **TQM** | ↓ rejection rate, ↑ product quality | Quality up to **+15%** |
| **Production technology** | ↓ production time per unit | Up to **−20%** |
| **Continued training** | ↓ staff turnover, ↓ rejects, ↓ production time per unit | Doubtful that **> EUR 4,000 / person / period** is worthwhile |

---

## 7. Finance
- Customers pay after **90 days = next period** (turnover shows as accounts receivable now, cash next period).
- **Overdraft (short-term):** automatic if cash below minimum **[P]**; auto-repaid next period; interest **[P]** (expensive).
- **Long-term loan:** must apply; cash **same period**; cheaper than overdraft; repay by giving notice (redemption next period).
- **Fixed-term deposit:** invests surplus for **2 periods**.
- **Export factoring:** per market; converts receivables to immediate cash for a fee **[P]**.
- **Machine sale / stock reduction:** release cash.
- Minimum cash and **max debt-equity ratio (credit limit) [P]**. Manual: exceeding the limit = **insolvency** → instructors may wind up the firm or grant emergency credit. **FAQ: busting ~160% D/E is effectively insolvency — possible ejection, score cuts, random spend cuts.** Watch D/E closely.
- Taxes and dividends are cash out at period end.
- **Depreciation is auto-reinvested each period** → capacity doesn't decay from aging (single shift). Double shift shortens machine life.

### Currency / FX
- Approx rates: **1 USD ≈ 0.778 EUR · 1 CNY ≈ 0.125 EUR · 1 INR ≈ 0.014 EUR** (effective rate each period in the Management Report; quoted EUR-based).
- **Exchange-rate fixing (forward):** decided **per export market** (NOT Germany/EUR), covers the whole market's turnover. Forward-fix = lock forward rate, no FX gain/loss later (costs commission). No fixing = booked at spot, FX gain/loss lands next period.

---

## 8. Timing map — immediate vs next-period (lead–lag)
**Immediate this period:** overtime; sell machines; communication spend; lean management; product policy/quality spend; price changes; market research reports; export factoring; long-term loan proceeds; deposits.

**Takes effect NEXT period:** second shift; buy machines; hire workers (train 1 period); dismiss workers; raw-material & bought-in orders (1 period delivery); long-term loan **repayment** (redemption).

---

## 9. Decision sheet — full lever checklist (per period)
**Company:** Lean management spend · Dividend payout.
**Sales (per product × per market where relevant):** Product policy spend · Price · Communication spend · Transport quantities (central→branch) · Sales-branch budget · Sales-personnel (key-account) training · Market research (Types 1–4).
**Purchasing:** Market research · Raw materials (Aurit/Bekat/Calot, normal or rush) · Bought-in goods (Alesa/Bordo).
**Production:** Planned production quantities · Overtime hours · Hire/dismiss personnel · Buy/sell machines · Lean production · TQM · Production technology · Continued training.
**Financial:** Long-term loans (raise/repay) · Fixed-term deposits · Export factoring · Exchange-rate fixing (per export market).

> **Sales branch budget ≠ branch storage cost.** Branch budget = order-processing/delivery
> capacity for that market. Min branch spend ≈ `(planned Alesa + planned Bordo units) ×
> variable cost + fixed cost` **[P]**. Under-fund it and sales fail to complete even if demand
> and stock exist. Branches can't be closed; stock can't move back or between branches.

> **Miss the deadline → Period 0 decisions are auto-repeated.** Always submit.

---

## 10. Market research reports available
- **Type 1:** Selling prices of all companies in all markets (+ our deviation from average).
- **Type 2:** Sales-branch expenses of all companies, total sales, market shares (ours).
- **Type 3:** Total product advertising of all companies per market (+ our share).
- **Type 4:** General economic climate + market-specific developments.
- Sales-side and purchasing-side research both exist; costs **[P]**. Without research we only learn of changes *after* they've happened.
