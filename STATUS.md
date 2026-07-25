# STATUS — resume here

> **Purpose:** this repo is worked on with an AI assistant (Claude) across sessions/machines.
> The git repo does NOT contain the chat history, so this file captures the *live state* of
> where we are, so any session (or any teammate) can pick up cold. **Update this file at the
> end of every working session.**

_Last updated: 2026-07-25 (Doing Phase, Period 1 decision under active debate)._

## How to resume in a fresh chat
Paste something like this to the assistant:
> "This is my DMS Simulation repo (iBizSim BM 6, Doing Phase, team Monkey Shoulder / Company 1-4).
> Read `README.md`, then `STATUS.md`, then `00_Reference/Simulation_Cheatsheet.md` §0, then the
> Period 1 work in `02_Rounds/Round_1/`. We're mid-debate on the Period 1 decision — pick up
> from the 'Open questions to the team' in STATUS.md."

Reading order for the assistant: **README.md → STATUS.md → 00_Reference/Simulation_Cheatsheet.md (esp. §0 Doing-Phase deltas) → 02_Rounds/Round_0_Baseline/inputs/Period_0_Baseline_Summary.md → 02_Rounds/Round_1/**.

## Where we are right now
- **Phase:** real, scored **Doing Phase**. Mock phase (3 rounds) is archived under `00_Reference/Mock_Phase_Learnings/` as a learning resource only.
- **Period 0** = pre-set symmetric baseline (all 4 companies identical, 25% share everywhere). Fully parsed in `02_Rounds/Round_0_Baseline/inputs/Period_0_Baseline_Summary.md`. Trackers seeded.
- **Period 1** = our **first real decision**. Decision screens have been seen (Company / Sales / Purchasing / Production / Finance); default values shown are P0's carried-over numbers. **We are mid-debate — no Period 1 numbers finalized or submitted yet.**

## The Period 1 debate — current state (NOT yet resolved)
Full analysis + the team's demand worksheet are in `02_Rounds/Round_1/Pre_Round_Input_Brief_WIP.md`. Short version:

**The dominant fact:** we're sitting on a large **central-store finished-goods buffer** that was initially overlooked — Alesa ~70,064, Bordo ~65,200, Carti ~15,050 units (central store), *on top of* branch-store stock. Total system coverage ≈ **Alesa 1.6 periods, Bordo 0.87, Carti 1.16**. We paid €620,942 in finished-goods storage in P0. → This round should be an **inventory-drawdown period, especially for Alesa** (a declining product we're overstocked on). Produce near-zero Alesa; moderate Bordo; Carti is the one product where producing more is justified.

**Two corrections the assistant made to its own first-pass reco (both prompted by Akshay):**
1. Neither the first reco nor the team worksheet had netted the **central-store** inventory (only branch-store). This is the biggest miss and changes production materially.
2. Be skeptical of **demand forecasts** (the growth %s and the Carti "50% of Alesa" figure are the softest inputs). We're insulated from forecast error on Alesa/Bordo by the inventory cushion; the real forecast risk is **under-stocking Carti** (the growth product) — worsened by the new 50%-order-cancellation rule.

**Knock-on effects still to work through:**
- Producing much less → consuming less raw material → smaller raw-material orders are now correct (also dodges the flagged **+20% raw-material price** hike and the **200,000-unit raw-material storage cap**). BUT the raw material already ordered in P0 for this period's delivery is large (Aurit 130k / Bekat 280k / Calot 230k / Dimut 20k) and locked — combined with low production this could breach the 200k cap at period end. **Must go in the P&L/liquidity check before submitting.**
- Low production → idle capacity this period. Do NOT reflexively sell machines (that was the mock-phase whiplash mistake) — we need them for Bordo/Carti growth and to rebuild buffer before the **Period 3 production vacation** (15 working days closed). Thread: draw down excess inventory now, keep a strategic buffer for P3.

## ⛔ Open questions to the team (answer these to unblock the Period 1 production plan)
1. **Where did the demand growth %s come from?** (Alesa −50%/−50%/−30%/+5%, Bordo +3%/+2%/+5%/+5% across Ger/US/China/India.) If the Alesa figures are the manual's *historical cumulative* drop (year1→year3) applied again as a *forward per-period* rate, we're double-counting the decline and the Alesa forecast is too pessimistic.
2. **Idle-capacity appetite:** OK to run ~50–60% machine utilization this period to draw down inventory, holding all 160 machines? (Assistant's recommendation: yes, hold machines.)
3. **P3 vacation buffer:** how much finished-goods cushion do we want to carry *into* Period 3? Sets the floor on how far we draw inventory down now.

## Immediate next step
Once the 3 questions above are answered, the assistant rebuilds the production-required table properly (netting **both** inventory layers, grossing up for the 33% deliverable-part timing, back-solving raw-material orders against the 200k cap), then fills in final numbers in `02_Rounds/Round_1/` and the team submits + records in `decisions/`.

## Longer-running open items
- [ ] Functional ownership within the team (who owns Sales/Production/Purchasing/Finance) — `01_Strategy/Company_Policy_and_Strategy.md` §4.
- [ ] Doing Phase **List of Parameters** (exact BOM incl. Dimut ratio, storage rebate/surcharge thresholds, machine economics, min cash, credit limit, comms fading %) — not yet received; some values inferable from the P0 report.
