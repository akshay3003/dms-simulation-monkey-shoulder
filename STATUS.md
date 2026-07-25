# STATUS — resume here

> **Purpose:** this repo is worked on with an AI assistant (Claude) across sessions/machines.
> The git repo does NOT contain the chat history, so this file captures the *live state* of
> where we are, so any session (or any teammate) can pick up cold. **Update this file at the
> end of every working session.**

_Last updated: 2026-07-25 (Period 1 results in; **Period 2 decision recommended, ready to submit**)._

## How to resume in a fresh chat
> "This is my DMS Simulation repo (iBizSim BM 6, Doing Phase, team Monkey Shoulder / Company 1-4).
> Read `README.md`, `STATUS.md`, `00_Reference/Simulation_Cheatsheet.md` §0, then
> `02_Rounds/Round_1/analysis/Results_Analysis.md` (what went wrong in P1) and
> `02_Rounds/Round_2/Pre_Round_Input_Brief.md` (the P2 plan). We're on the Period 2 decision."

## Where we are right now
- **Phase:** real, scored **Doing Phase**. Mock phase archived under `00_Reference/Mock_Phase_Learnings/`.
- **Period 0** = symmetric baseline (all 4 companies 25% everywhere). Parsed in `Round_0_Baseline/`.
- **Period 1** = first real decision — **SUBMITTED, results received.** It was a **€2.99M loss**
  (BSC 6.25→4.85, share 25→21.74%, image 100→90). Full diagnosis in
  `02_Rounds/Round_1/analysis/Results_Analysis.md`; what we submitted in `.../decisions/Decision_Log.md`.
- **Period 2** = current decision. **Recommendation finalized** in
  `02_Rounds/Round_2/Pre_Round_Input_Brief.md` and submit-ready XML in
  `Recommended_Decisions/DecisionsReport_P2_Recommended.xml`. **Not yet confirmed submitted** —
  record final entries in `Round_2/decisions/Decision_Log.md` once entered on the platform.

## The 3 things that sank Period 1 (don't repeat)
1. **Alesa USA communication entered as 19,600** (should be ~190k) → USA Alesa share **6.98%**, sold 3,260. A dropped digit. **Maker-check every comms cell.**
2. **Bordo stocked out** (6,797 unfilled) — we drew the buffer to ~0 and produced only 8,000 → image → 90. **Produce to demand net of inventory.**
3. **€10M loan we didn't need** + **664k raw material vs the 200k cap** (€664k storage) + redundant USA factoring.

## Period 2 plan — the load-bearing calls
- **Alesa USA:** comms → 190,000, price → 166 (match Maverick), **transport → 0** (12,840 already in the USA branch). Clears the ~52k Alesa glut.
- **Bordo:** produce **120,000** (buffer is gone — this is what prevents a repeat stockout, and banks ~20k for the P3 vacation); modest price raise (215/–/1690/23500) where supply-short; trim China/India comms.
- **Carti:** hold price, keep comms high — it's working (23–28% share, best momentum).
- **Company:** Lean 150,000 · Dividend **0%** (loss). **Finance:** redeem €10M loan, stop factoring, no new borrowing, order **no** raw material.
- Demand forecasts right-sized to ~24% shares (team's first pass implied 29–37% — too hot; corrected in the brief).

## ⚠️ Known-coming: Period 3 production vacation (3-week / 15-day shutdown)
Build finished-goods buffer in P2 (Bordo esp.) and consider bought-in orders that land in P3.

## Open / housekeeping
- [ ] Drop the raw P1 report XMLs into `02_Rounds/Round_1/inputs/` (figures already captured in the analysis).
- [ ] Confirm P2 was submitted and log the actual entries in `Round_2/decisions/Decision_Log.md`.
- [ ] `Decision Entry/` at repo root holds **mock-phase** template XMLs (2 products / 3 materials) — NOT real Doing-phase decisions; ignore or clean up.
- [ ] Functional ownership within the team — `01_Strategy/Company_Policy_and_Strategy.md` §4.
- [ ] Doing-Phase **List of Parameters** still not received (storage rebate/surcharge thresholds, exact machine economics, fading %).
