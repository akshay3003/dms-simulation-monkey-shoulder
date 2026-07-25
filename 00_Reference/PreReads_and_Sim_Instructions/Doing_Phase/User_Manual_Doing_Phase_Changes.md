# iBizSim BM 6 — Doing Phase — Changes & Additions (V.25.02)

> Transcribed from `User_manual_doing_phase V.2502.pdf`. This is the addendum manual for the
> **real, scored simulation** ("Doing Phase") that follows the mock/learning phase. It
> **layers on top of** the Learning Phase manual (`00_Reference/PreReads_and_Sim_Instructions/`)
> — read both. Where this doc conflicts with the Learning Phase manual, **this one wins** for
> the real run.
>
> Confirmed: fresh Period 0, identical for all companies, does not carry forward any mock-phase
> data. First real decisions are for **Period 1**.

## 1. Products — now THREE, not two
### 1.1 Alesa — now in decline, re-launching
- Entered **degeneration phase** in Germany & USA (with a short delay in China & India).
- Demand volume down **~50% in Germany/USA** and **~30% in China/India** (comparing period-0
  this year vs. period-0 of the mock/first year).
- Company has decided to **re-launch** Alesa to slow the decline.
- Personal preferences (brand loyalty) for Alesa are **slowly disappearing** →
  **demand is becoming increasingly price-sensitive.** Price moves on Alesa will bite harder
  than before.

### 1.2 Bordo — still growing, but slowing
- Still in the **expansion phase** in Germany & USA; China & India also show substantial
  interest.
- We've built a **substantial loyal customer base in all markets** (this is new — loyalty
  wasn't guaranteed at this level in the Learning Phase framing).
- **Growth is sluggish this year vs. last year** — don't expect the same growth rate as before.

### 1.3 Carti — brand new product
- Newly developed, **already introduced in Period 0** in all four markets; some initial
  demand already fulfilled, marketing campaign already running, infrastructure already prepped.
- **No substitution between Alesa, Bordo, and Carti** — they don't cannibalize each other.
- Market research estimate: Carti sales could reach **40–60% of current Alesa sales**,
  depending on price and marketing spend.
- Raw material requirements for Carti (bill of materials) are in the **List of Parameters**
  (not yet in hand — **new raw material Dimut is involved**, see §3 below).

## 2. Vacations — production shuts down for 3 weeks in Period 3
- Labor union negotiated a **3-week (15 working day) vacation in production only**, landing
  in **Period 3**.
- Only production closes; every other function (sales, purchasing, finance) works normally.
- **Deliverable part of produced goods in Period 3 is reduced substantially** because of this.
- **Planning implication:** build up finished-goods stock and/or lean on WIP ahead of Period 3;
  don't plan Period 3 as a normal-capacity production period.

## 3. Initial stock values (Period 0, real Doing Phase)
| Item | Value |
|---|---|
| Aurit (raw material) | EUR 10.00/unit |
| Bekat (raw material) | EUR 20.00/unit |
| Calot (raw material) | EUR 22.00/unit |
| **Dimut (raw material — NEW)** | EUR 30.00/unit |
| Alesa (finished goods) | EUR 111.00/unit |
| Bordo (finished goods) | EUR 119.00/unit |
| **Carti (finished goods — NEW)** | EUR 161.00/unit |

> These are Doing Phase Period-0 figures — don't confuse with the Learning Phase manual's
> illustrative Period-0 numbers (Alesa €120/Bordo €135.56), which were a *different, sample*
> dataset for teaching purposes.

## 4. Raw material storage cap — NEW constraint
- Combined raw material storage capacity: **200,000 units total** (all raw materials combined,
  since storage space per unit is roughly the same across materials).
- If period-end total stock on hand **exceeds 200,000 units**, you must **rent additional
  storage** — extra capacity and its cost are in the List of Parameters (still needed).
- This cost is **automatic**, charged at period end, based on total stock on hand.
- **Planning implication:** don't over-order raw materials "just in case" — excess isn't just
  dead capital anymore, it triggers an explicit storage-rental cost once you cross 200k units.

## 5. Purchasing — standard quantity pricing, rebates & surcharges
- Suppliers now quote a **standard price for a standard quantity**.
- Order **less** than standard quantity → **surcharge**.
- Order **more** than certain levels → **rebate**.
- **Normal and urgent raw material orders are separate orders** for this purpose — each is
  evaluated against the standard-quantity threshold independently (exact thresholds/amounts:
  List of Parameters, still needed).

## 6. Customers — much harsher stockout penalty than the Learning Phase
- Customers **are no longer willing to wait** for delayed delivery.
- If we can't fulfill an order, **half of the unfulfilled customers cancel outright** — this
  is an explicit, hard 50% cancellation rule.
- This is **stricter** than the Learning Phase manual's softer framing (customers "may wait,"
  "may cancel," or "competitors absorb the demand" as three possible scenarios). In the Doing
  Phase, expect roughly half of any shortfall to simply be **lost demand**, not deferred.
- **This raises the cost of stockouts substantially** — the Germany/USA backlog-growth problem
  we saw in the mock phase would be far more damaging under this rule. Sales-branch budgets,
  transport quantities, and production planning need to be even more conservative about
  guaranteeing delivery.

## 7. Tax — real tax bite now (per environment-update slide, confirm exact rate in List of Parameters)
- Tax shield reduced; profits chargeable at **~40%** (per the professor's slide — cross-check
  against the actual List of Parameters once available). The mock phase P3 report showed
  **zero tax** only because of accumulated losses — don't assume that continues once profitable.

## 8. Macro outlook by market (Period 0 of the real Doing Phase / "third year")
> This is the "past year" narrative — i.e., what happened in the (unplayed, skipped) second
> year, setting context for where each market stands as Period 1 decisions begin.

- **Germany:** Lost its spot as world's largest exporter to China; leveraging its economic
  weight to hold the EU together (some risk to the Euro). Competitive advantage under threat in
  many sectors, but fiscal strength + EU leadership role suggest **modest growth next quarter**.
  Notably, the economy is reacting to these recovery signals with **"surprising nonchalance"**
  — don't expect demand to snap back quickly even if the macro data improves.
- **U.S.A.:** Rating agencies turning more positive (AAA not yet restored). Recession not
  imminent (needs 2 consecutive quarters of contraction, not currently on the horizon).
  Possible upside from a commodity-demand resurgence and China. Domestic economy has
  **"uneventful prospects."** Most indicators point toward **inflation**; overall mood is
  ambiguous.
- **China:** State-led investment driving world-leading growth; huge infrastructure demand;
  now the world's largest exporter; top FDI destination. **Currency revaluation pressure is
  building** — economists disagree sharply on what happens to the economy if/when CNY
  revalues. **Watch this as an FX risk factor specifically for CNY.**
- **India:** "The exciting market everyone looks forward to." Rule of law is a strength, but
  policy dissent creates friction/"speed breakers." Liberalization draws global investment;
  young/growing population; **domestic consumption drives growth, reducing export dependence.**
  Held back by **weak infrastructure and a high fiscal deficit**, keeping growth behind China.

## Still needed before Period 1 planning is complete
- [ ] **List of Parameters (Doing Phase)** — Carti's bill of materials, raw-material storage
      rebate/surcharge thresholds and rental costs, exact tax rate, min cash, credit limit,
      fading rates, all cost rates. This is the single most important missing document.
- [ ] The actual **Period 0 Management Report** for the Doing Phase (opening balance sheet,
      capacity, image, etc. for the real run).
- [ ] Confirm the **40% tax rate** and any "tax shield" mechanics against the List of Parameters.
