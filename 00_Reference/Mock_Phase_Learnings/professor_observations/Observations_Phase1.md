# Professor's Observations on Phase 1 (Mock/Learning Phase) Submissions

> Transcribed from `Observations on Phase 1 submissions.pdf`. This is **batch-wide** feedback —
> the professor combined representative points from multiple teams' end-of-phase written
> reflections (shown in *italics* below are the professor's responses to each point). Some
> points may be from our team, some from others — treat all of them as **generalizable rules
> for the real Doing Phase**, not as a specific critique of us alone, unless a point matches
> our own data (flagged below where it does).

## Point-by-point (team reflection → professor's response)

1. **"To run the double shift, we did not do proper manpower planning. Next time we will plan
   manpower better so we don't have to purchase products from outside."**
   → *Product purchase (bought-in goods) has a period lag. If manpower wasn't planned in
   advance, buying-in won't help either, because of that lag — unless bought-ins were ordered
   the prior period.*
   **Rule: capacity gaps can't be patched same-period by buying in finished goods — that order
   also takes a period to arrive. Plan manpower/capacity at least one period ahead of the
   demand you're trying to serve.**

2. **"We learnt that back orders should be subtracted from inventory first, and the final
   number used for production."**
   → *Valid — but also remember normal orders from the prior period (including P0) before
   jumping to urgent orders. WIP from the prior period is already available this period. **No
   need to aim for 3x the requirement just because of the 1/3 deliverable part** — that ratio
   is about timing of delivery, not a multiplier on how much to produce. Running 2 shifts helps
   THIS period's deliverable part (faster to market), it doesn't automatically increase total
   production output on its own.*
   **Rule: net backlog against on-hand inventory + incoming WIP before sizing new production.
   Don't over-produce to "compensate" for the deliverable-part fraction — that's a timing
   mechanic, not a shortfall to fill with extra volume.** ⚠️ *This directly matches what we
   nearly got wrong in the mock's Period 3 (see `Lessons_Learned.md` §2 on stockouts) — worth
   double-checking our production-sizing logic each round against this exact rule.*

3. **"When cash was poor, we used factoring for one high-revenue location to improve cashflow."**
   → *Makes sense if you need a large amount of cash (otherwise factor a small market).
   **Factoring is automatically priced at the forward rate** — so if you were already planning
   forward cover for, say, USA, you could factor that market instead and skip paying for
   forward cover separately.*
   **Rule: factoring and forward FX fixing overlap — if a market needs both cash now and FX
   protection, factoring can deliver both at once instead of paying for a separate forward
   contract. Don't double-pay for the same protection.**

4. **"There should be a maker-checker concept to avoid entry errors — e.g. we missed sales
   branch capacity for India, leading to zero sales in the Indian market."**
   → *Very valid — you cannot afford an entry error in the real phase.*
   **Rule: before submitting any period's decisions, have a second team member independently
   check the entered numbers against the intended plan — especially sales branch budgets
   (getting this wrong doesn't just limit sales, it can zero them out entirely).**

5. **"Use export factoring next phase to improve cash flow."**
   → *Yes and no — yes, explore all means to avoid insolvency; no, because factoring is
   expensive and should be a **last resort**, after cheaper options like selling excess capacity.*
   **Rule: factoring is a last-resort liquidity tool, not a default one. Sequence: cut costs /
   sell unneeded assets → short-term borrowing → factoring, roughly in that order of preference.**

6. **"Apply exchange rate fixing to mitigate currency risk."**
   → *Conservative — consider the actual outlook for each currency first, then decide whether
   to fix.* **Directly relevant now: the Doing Phase manual flags China revaluation pressure
   and India's own risk profile — this is exactly the kind of outlook information that should
   drive a market-by-market fixing decision, not a blanket "always hedge" policy.**

7. **"We focused on both increasing revenue and reducing cost for maximum efficiency."**
   → *Good instinct, but be careful: **dropping price tends to cause losses — aim to cut cost
   instead. When raising price, go incremental so you don't kill demand.***
   **Rule: price is a demand lever but a blunt one on the downside (cuts hurt profit directly,
   per the Balanced Scorecard's profit weighting) — treat cost reduction as the primary lever
   for "efficiency," and treat price increases as gradual, not price cuts as a fix.**

8. **"The P&L sheet should be made before submission to know the exact profit and cash
   position."**
   → *Absolutely — before the real phase starts, build templates for the liquidity statement
   too, so you can estimate the solvency ratio before submitting.*
   **Action item: build a lightweight P&L + liquidity projection template we fill in as part of
   the `Pre_Round_Input_Brief.md` process, before finalizing any round's decisions — not just
   after seeing results.**

9. **"Carti: €270 base price, up to €325 as a premium depending on demand."** *(This point is
   about the new product Carti — interesting confirmation that other teams were already
   thinking about Carti pricing bands even during the mock/Phase-1 debrief, ahead of the Doing
   Phase manual we just received.)*
   → *Smart not to plan on dropping prices, but be careful about the size of price increases
   and keeping prices continuous across quarters — **erratic pricing itself damages image**
   (per the Learning Phase manual, continuity of price is an explicit image driver).*

10. **"Need to check the market via research reports — total market demand by category/country
    relative to competition — to inform pricing in line with production efficiency and
    delivery capacity."**
    → *True — and remember, the Balanced Scorecard's assessment also weighs profit, so don't
    chase share via price cuts without checking the profit impact.*

11. **"Our Bordo rejection rate stayed ~10% even after investing in product policy."**
    → *That rejection rate is genuinely high — but **product policy drives demand, not
    rejects.** Look at what actually reduces rejects (TQM, per the manual) instead.*
    **Rule: match the lever to the target metric — product policy ≠ TQM. Don't expect a
    product-policy spend to fix a quality/rejection problem.**

12. **"Our biggest mistake was idle machines with no balance between demand and capacity. We
    kept paying dividends even though we were running losses."**
    → *Avoid idle capacity — sell machines if genuinely not needed. And: **no dividends in the
    first couple of rounds**, especially while running losses.*
    **Rule (direct policy change for us): don't pay dividends while running a loss, especially
    early in the simulation. Idle capacity should be resolved by selling excess machines — but
    calibrate the sale size carefully (our own mock-phase mistake was overshooting this and
    selling 95 of 175 machines in one move, see `Lessons_Learned.md` §1 — "avoid idle capacity"
    doesn't mean "swing hard in the other direction.")**

13. **"Good planning means nothing if execution — especially logistics and sales readiness —
    doesn't match up."**
    → *True — the cost of slipping on distribution/sales-branch capacity is high.* Matches our
    own Germany/USA stockout problem in the mock phase exactly.

14. **"'What-if' scenario analysis needs to be strengthened, especially around demand forecasts."**
    → *Plan for scenarios where competitors run different demand-generation policies than we
    expect.* **Action item: each Pre_Round_Input_Brief should sanity-check our plan against at
    least one "competitor does something different" scenario, not just our own base case.**

15. **"Sales, production, and purchasing worked in silos — causing delays, mismatched plans,
    inefficiency."**
    → *Yes — and if finance isn't aligned with the other three either, the result is
    insolvency.* **Reinforces our existing functional-ownership need in
    `01_Strategy/Company_Policy_and_Strategy.md` §4 — decisions must be cross-checked across
    all four functions before submission, not made independently.**

16. **"When price reductions in India didn't work, a repositioning strategy would have been
    better than continuing to cut price."**
    → *Important: price reduction is not a cure-all — it also hurts RoE/profit.*

17. **"Going into P4 we'll raise prices in USA, China, India because we have significant unmet
    demand and our price cuts hurt the bottom line, leading to a loss."**
    → *Not too late to learn: price is a key profit lever, not just a demand lever.*

18. **"Watch spending — we have a high debt-to-equity ratio; plan finances better."**
    → *Easy to spend across the board — be disciplined about what's actually working, since
    costs mount quickly.*

## Consolidated action items for the real Doing Phase
- [ ] **No dividends while running a loss** (especially Periods 1–2).
- [ ] **Build a P&L + liquidity projection before every submission**, not just react to results
      after the fact — bake this into `Pre_Round_Input_Brief.md`.
- [ ] **Maker-checker on every decision entry** before submitting — assign someone other than
      the preparer to review the final numbers, especially sales-branch budgets per market.
- [ ] **Net backlog against inventory + WIP before sizing new production** — don't over-produce
      "to compensate" for the deliverable-part fraction.
- [ ] **Capacity gaps need ≥1 period of lead time** — manpower, machines, and bought-in goods
      all lag; can't patch a same-period shortfall with any of them.
- [ ] **Factoring is a last resort**, and can substitute for forward FX cover on the same
      market (don't pay for both).
- [ ] **Price cuts are a last resort, not a first response** — prefer cost reduction; raise
      prices incrementally, never erratically (image cost).
- [ ] **Match the lever to the metric**: product policy → demand; TQM → rejects/quality;
      training → production time/turnover/rejects. Don't misapply.
- [ ] **Cross-check every round's plan across sales/production/purchasing/finance** before
      submitting — no silos.
- [ ] **Given the Doing Phase's harsher 50% order-cancellation rule (see
      `Doing_Phase/User_Manual_Doing_Phase_Changes.md` §6), the "never stock out" priority from
      our strategy doc is now even more critical than it was in the mock phase.**
