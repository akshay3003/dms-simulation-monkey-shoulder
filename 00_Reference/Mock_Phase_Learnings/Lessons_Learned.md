# Mock Phase Lessons Learned — Monkey Shoulder (Industry 1, Company 4)

> Synthesized from `decisions_submitted/Decision_History.md` (Periods 1–4 decisions),
> `raw_results/Period_3/Period_3_Summary.md` (the one Management Report we have), and
> `market_research/Market_Research_Summary.md` (Periods 0–3 competitive intel).
> **Still missing:** Period 1 & 2 Management Reports, professor's observations. This doc
> will be revised once those land — treat it as v1, not final.

## 1. The central mistake: a capacity whiplash that cost real money
We scaled up hard in Period 2 (production +7%/+26%, hired 350 people, committed to a 2nd
shift, took a €10M long-term loan in P1) — then **reversed sharply in Period 3**: production
nearly halved, **95 of 175 machines sold** (a €3.42M book loss), and **365 people given
dismissal notice** right after hiring 350 the period before.

**Why this hurts, mechanically (per the manual):**
- Selling machines gets you a cash inflow *now* but the loss is often larger than it looks
  because proceeds are below book value — we effectively paid to reverse a decision one
  period after making it.
- Hiring 350 people, training them for a period, then issuing dismissal notice barely two
  periods later means we paid full wages for people who were about to produce nothing net —
  wasted personnel cost with no lasting capacity benefit.
- **Lesson: capacity decisions have a 1-period lag in both directions.** Before committing to
  a 2nd shift or a big hire, we should be confident the demand signal will hold for at least
  2–3 periods, not 1. Treat capacity changes as a slower-moving lever than pricing/comms.

## 2. Stockouts are compounding, and they're concentrated in one market
Unfilled order backlog grew **+32% in Period 3 alone** (23,069 → 30,511 units), worst in
**Germany** and **USA**. Market research confirms it: our Germany Alesa share fell from
25.6% (P1) to 22.8% (P3) — the exact market where the backlog is worst. This is the manual's
"inability to deliver" mechanic playing out in real numbers: unmet demand this period rolls
into next period's backlog, damages image the following period, and competitors absorb the
overflow.

**Lesson:** Sales-branch budget and transport-quantity decisions must be sized to actual
demand + backlog, not just this period's new orders. Check backlog explicitly every round
before setting transport quantities — it's an easy thing to under-count.

## 3. First-mover levers paid off — sometimes
- We were **first to invest in quality** (Period 2 TQM push, quality index 100→101.6, +1.2%
  vs industry). But **Top Notch made a much bigger move in Period 3** (100→115) and blew past
  everyone. A modest early move isn't enough if a competitor is willing to spend big later —
  don't assume being "first" locks in an advantage if the spend gap is small.
- **Maverick moved first on product policy** (Period 2), we followed in Period 3 and actually
  overtook them (we ended P3 at +7.3%/+18.2% above industry average vs Maverick's partial
  retreat). This one worked out — reacting a period behind a competitor's product-policy move
  was fast enough to catch up.
- **Lesson:** Quality/TQM gaps seem to need a bigger, decisive spend to hold a lead; product
  policy gaps are more forgiving of a 1-period-late response. Don't extrapolate from one data
  point though — this is a hypothesis to test in the real run, not a rule.

## 4. Our India strategy is our clearest working thesis
Sales-branch budget for India has been the **largest in the industry since Period 2**
(34.3M CU by P3, well above competitors), and it's paying off: Bordo India share climbed
23.9% → 31.5% → 34.5% across P1–P3. This matches the manual's product life-cycle framing
(Bordo growing fastest in China/India) and the Type-4 economic commentary (India's growth
story, despite emerging infrastructure/logistics risk flagged in P3).

**Lesson:** Doubling down on Bordo + India was directionally correct. The risk flagged in the
research (transport delays binding India's growth) is worth monitoring — if delivery
infrastructure becomes the constraint, this could turn into the same stockout problem we're
already seeing in Germany.

## 5. The "Benchmark company" (1-1) is confirmed inert — use it only as a yardstick
Its product policy, sales-branch budgets, and quality index never moved across 4 periods; only
its image decayed (passively, from not investing). **Never model it as a company that will
react to us** — it's a fixed baseline, useful for sanity-checking our own scores (e.g. we beat
its market share and image throughout) but not a strategic threat or ally.

## 6. Market research is cheap, directional, and worth buying every round
The purchasing-side reports gave one-period-ahead warning on raw material and bought-in
price moves every single period (Aurit, Bekat, Calot, Alesa/Bordo bought-in), each in the
5–10% range. We bought Type 1–4 + purchasing research consistently through the mock phase —
**keep doing this** in the real run; it's cheap insurance against being surprised by a price
move we could have priced in a period ahead.

## 7. Financial discipline gap
Profit-before-tax scored **0/10** on the Period 3 Balanced Scorecard despite decent
operational fundamentals (rejection rate, production time, quality all scored reasonably).
The loss was driven substantially by one-off items — the machine-sale loss (€3.42M) and
overdraft interest (€64,963, implying we ran short on cash and needed automatic short-term
credit). **Lesson:** the capacity whiplash in #1 wasn't just an operational misstep, it
directly wrecked the financial scorecard for the period. Financial and operational decisions
aren't separable — a "fix the stockout" production decision has to be checked against cash
and financing consequences before we commit to it.

## Carry-forward checklist for the real simulation
- [ ] Before any 2nd-shift / mass-hire / machine-sale decision, sanity check: does the demand
      signal justify holding this capacity level for 2+ periods, not just 1?
- [ ] Every round: compare new orders + backlog against planned transport quantities, per
      market, before finalizing sales branch budgets — don't just look at "new orders this period."
- [ ] Buy Type 1–4 (sales) + purchasing market research every round we can afford it; feed the
      one-period-ahead raw material/bought-in price signals directly into next round's purchasing plan.
- [ ] Treat any TQM/quality move as needing a decisive spend, not a token one, if we want to
      hold a lead — check competitor quality index via Type 3 research before committing.
- [ ] Keep leaning into India/China for Bordo — validated thesis from the mock phase — but
      watch for delivery/logistics constraints emerging as the volume grows.
- [ ] Before finalizing any production/capacity decision, check its cash and financing
      knock-on effects (overdraft risk, one-off gains/losses) — don't evaluate it purely as an
      operations decision.
