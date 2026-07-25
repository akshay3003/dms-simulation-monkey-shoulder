# DMS Simulation — Monkey Shoulder (Company 1-4)

> 👉 **Resuming work (new machine / new chat)? Read [STATUS.md](STATUS.md) first** — it holds the
> live state of the current decision that the git history alone doesn't capture.

Workspace for the iBizSim BM 6 "International Business Simulations" course at SPJIMR.
Goal: **optimize learning and winning** — every round we produce a recommendation, the
team decides, we log what we actually submitted, then we check results against the
hypothesis and feed learnings into the next round.

## Who's who
- **Us:** Company `1-4`, team name **Monkey Shoulder**. Members: see [00_Reference/Team_Roster.md](00_Reference/Team_Roster.md).
- **Competitors:** `1-2` Top Notch, `1-3` Maverick. `1-1` Benchmark company is a static reference, not an adaptive rival.

## Phase note
We ran **3 mock rounds ("Phase 1" / Learning Phase)** as practice. The real, scored simulation
is the **"Doing Phase"** — a fresh Period 0, doesn't carry forward any mock-phase numbers, but
**does change several rules**: a third product (**Carti**) joins Alesa (now degenerating,
being relaunched) and Bordo (still growing, slower); unfulfilled orders now **cancel 50%
immediately** (much harsher than the mock phase); raw material storage is capped at 200,000
units; purchasing now has standard-quantity rebates/surcharges; real tax (~40%) applies; and
production shuts down for a 3-week vacation in Period 3. Full detail:
`00_Reference/PreReads_and_Sim_Instructions/Doing_Phase/`.

The mock rounds aren't wasted: they're archived in `00_Reference/Mock_Phase_Learnings/` as a
**learning resource** — mechanics, cause-and-effect, competitor behavior (including confirming
the Benchmark company 1-1 is a static, non-adaptive reference), and the professor's own
batch-wide feedback — distilled into `Lessons_Learned.md` and `professor_observations/`, not
tracked as scored performance.

## Folder structure
```
00_Reference/         Static knowledge: manual, FAQ, cheat-sheet, roster, parameters (as issued)
  PreReads_and_Sim_Instructions/
    Doing_Phase/          Real-run manual addendum, environment-change slide, per-period FX advisories
  Mock_Phase_Learnings/   Archive of the 3 mock rounds — raw results + prof's observations + distilled lessons
01_Strategy/          Our living company policy & strategic hypotheses — update, don't recreate
02_Rounds/            One folder per period, e.g. Round_1, Round_2...
  Round_N/
    inputs/           Management Report / parameters PDF you share for that round
    Pre_Round_Input_Brief.md   Claude's recommendation, produced BEFORE you submit decisions
    decisions/
      Decision_Log.md          What we actually submitted + why it differs from the recommendation
    analysis/
      Results_Analysis.md      After the report lands: did it play out as hypothesized?
03_Trackers/          Cross-round CSVs: KPI_Tracker.csv (our own numbers), Competitor_Tracker.csv
_Templates/           Blank versions of the per-round docs — copied into each new Round_N folder
```

## Workflow each period
1. **You share** the new Management Report (and updated List of Parameters, if changed) → drop into `02_Rounds/Round_N/inputs/`.
2. **I update** `03_Trackers/*.csv` with the new numbers, and check the prior round's `Results_Analysis.md` against what actually happened.
3. **I produce** `Pre_Round_Input_Brief.md` for the new round — recommended levers, watch-outs (especially lead-lag effects — see cheat-sheet §8), and open questions for the team.
4. **Team discusses and decides.** Whoever enters decisions on the platform should record the final numbers in `decisions/Decision_Log.md`, noting any deviation from the recommendation and why.
5. Repeat.

## Reference
- [Simulation_Cheatsheet.md](00_Reference/Simulation_Cheatsheet.md) — distilled mechanics, formulas, and the "expert opinion" benchmarks from the manual (lean mgmt caps, TQM caps, comms diminishing-returns threshold, etc). Read this before every brief.
- [Team_Roster.md](00_Reference/Team_Roster.md) — who's on which company.
- [Company_Policy_and_Strategy.md](01_Strategy/Company_Policy_and_Strategy.md) — our objectives, playbook priorities, functional ownership.
- Original PDFs: `00_Reference/PreReads_and_Sim_Instructions/`.

## Real Doing Phase Period 0 baseline — captured
Full opening state (Management Report, Market Research, Decision Report) is archived and
parsed in [02_Rounds/Round_0_Baseline/inputs/Period_0_Baseline_Summary.md](02_Rounds/Round_0_Baseline/inputs/Period_0_Baseline_Summary.md).
Highlights: all 4 companies opened identical (25% share everywhere); real production
times/rejection rates confirmed (Alesa 40min/4%, Bordo 18min/8%, Carti 36min/10% — these
differ from the Learning Phase sample, use these); **40% tax rate confirmed**; **P0 FX fixing
was already set to Germany=no / USA,China,India=yes**; and purchasing research flags a
**~20% price jump on all 4 raw materials for Period 1 orders** — factor this into the Period 1
purchasing decision. `03_Trackers/*.csv` seeded with this baseline.

## Still open
- [ ] Confirm functional ownership within the team — see §4-5 of the strategy doc.
- [ ] Get the actual **Doing Phase List of Parameters** file — Carti's exact bill of materials
      (incl. Dimut ratio), storage rebate/surcharge thresholds, machine economics, min cash,
      credit limit, fading %. Some of these are now roughly inferable from the P0 report but
      not confirmed.
- [ ] Awaiting the **Period 1 decision matrix/template** (user is sending next) before
      producing the Period 1 Pre-Round Input Brief.
