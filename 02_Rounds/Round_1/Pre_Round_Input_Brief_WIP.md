# Pre-Round Input Brief — Period 1 — ⚠️ WORK IN PROGRESS (debate not resolved)

> **Status:** mid-debate, NO numbers finalized or submitted. Do not treat anything here as
> final. Resolve the 3 open questions in `STATUS.md` before building the final production plan.
> This file preserves the analysis + the team's demand worksheet so we can resume cold.

## A. The team's demand worksheet (transcribed from the image — was not in the repo before)
Method the team used: **Previous-period sales × (1 + Market Growth %) = Forecast Demand;
× (1 + 5% safety buffer) = Planned Demand; − Opening Inventory @ (branch) Store = Production
Required.** ⚠️ Note this nets **branch** inventory only — NOT the large central-store buffer
(see §B), which is the main correction.

### Alesa
| Parameter | Germany | USA | China | India |
|---|---|---|---|---|
| Previous period sales | 13,000 | 14,000 | 12,500 | 13,500 |
| Market growth % | −50% | −50% | −30% | +5% |
| Forecast demand | 6,500 | 7,000 | 8,750 | 14,175 |
| Safety buffer % | 5% | 5% | 5% | 5% |
| **Planned demand** | 6,825 | 7,350 | 9,187.5 | 14,883.75 |
| Opening inventory @ store (branch) | 3,500 | 3,600 | 3,500 | 3,600 |
| **Production required (team)** | 3,325 | 3,750 | 5,687.5 | 11,283.75 |

### Bordo
| Parameter | Germany | USA | China | India |
|---|---|---|---|---|
| Previous period sales | 25,000 | 20,000 | 26,000 | 23,000 |
| Market growth % | +3% | +2% | +5% | +5% |
| Forecast demand | 25,750 | 20,400 | 27,300 | 24,150 |
| Safety buffer % | 5% | 5% | 5% | 5% |
| **Planned demand** | 27,037.5 | 21,420 | 28,665 | 25,357.5 |
| Opening inventory @ store (branch) | 3,700 | 4,300 | 3,800 | 4,500 |
| **Production required (team)** | 23,337.5 | 17,120 | 24,865 | 20,857.5 |

### Carti  (forecast = 50% of Alesa previous-period sales, per manual's "40–60% of Alesa")
| Parameter | Germany | USA | China | India |
|---|---|---|---|---|
| Prev period sales of Alesa | 13,000 | 14,000 | 12,500 | 13,500 |
| % of Alesa | 50% | 50% | 50% | 50% |
| Forecast demand | 6,500 | 7,000 | 6,250 | 6,750 |
| Safety buffer % | 5% | 5% | 5% | 5% |
| **Planned demand** | 6,825 | 7,350 | 6,562.5 | 7,087.5 |
| Opening inventory @ store (branch) | 500 | 500 | 400 | 400 |
| **Production required (team)** | 6,325 | 6,850 | 6,162.5 | 6,687.5 |

**Team totals (transport/production required, branch-netted only):** Alesa 24,046 · Bordo 86,180 · Carti 26,025.

## B. The correction: net the CENTRAL-store buffer too (the big miss)
P0 Management Report shows finished goods in the **central store** (separate from, and on top of, the branch stocks above):

| Product | Central store | Branch stores | Total in system | vs P0 sales | Coverage |
|---|---|---|---|---|---|
| Alesa | 70,064 | 14,200 | 84,264 | 53,000 | ~1.6 periods |
| Bordo | 65,200 | 16,300 | 81,500 | 94,000 | ~0.87 periods |
| Carti | 15,050 | 1,800 | 16,850 | 14,500 | ~1.16 periods |

Central-store stock is fully available for transport now (NOT subject to the 33% deliverable-part rule — that's only for current-period production). Netting it:
- **Alesa:** transport need ~24,046 vs 70,064 in central store → **produce ≈ 0**, draw the stockpile down (and it's a *declining* product — producing more = building a write-down; also we pay ~€621k/period finished-goods storage).
- **Bordo:** transport need ~86,180 vs 65,200 central → produce enough to cover the ~21k gap (with deliverable-part timing gross-up — needs proper calc).
- **Carti:** transport need ~26,025 vs 15,050 central → the one product where meaningful production is justified; also the growth bet.

## C. Skepticism on the forecast (Akshay's 2nd challenge)
- Growth %s are the softest inputs. **Open Q1:** are Alesa's −50%/−50%/−30% the manual's *historical cumulative* drop (year1→year3) mis-applied as a *forward per-period* rate? If so, Alesa forecast is too pessimistic (double-counting). Doesn't change much operationally (we're overstocked either way) but matters for how hard we draw down.
- Carti's "50% of Alesa" is an **unvalidated** manual estimate — we've never tested Carti demand above the 14,500 we chose to offer in P0. The inventory cushion insulates us from Alesa/Bordo forecast error; the real exposure is **under-stocking Carti** (growth lost, half permanently under the new 50%-cancellation rule). Err slightly high on Carti.

## D. Draft lever recommendations (directional — confirm after open questions)
| Lever | P0 value | Draft P1 reco | Rationale |
|---|---|---|---|
| Lean mgmt | 90,000 | hold | 450k accumulated hasn't moved throughput off 40 days yet |
| Dividend | 2% | hold 2% | profitable, so not the "dividend-in-a-loss" mistake; no reason to raise mid cost-shock |
| Product policy A/B/C | 50k/200k/300k | hold | zero competitive signal yet (P0 symmetric); revisit P2 after Type 1–3 research |
| Prices (all) | flat | hold flat | no backlog, no elasticity signal; price cuts hurt RoE (prof); increases only vs unmet demand (none) |
| Communication | see P0 | shift some USA→China/India | USA comms/turnover ≈7.85% (near 8% ceiling); China 4.7%, India 5.2% have headroom, and are the growth markets |
| Production A/B/C | 57,150/100,000/14,500 | **~0 / moderate / up** | inventory drawdown, esp. Alesa (see §B) |
| 2nd shift / hire / machines | no/7/0 | hold; do NOT sell machines | avoid mock-phase whiplash; keep capacity for Bordo/Carti + P3 rebuild |
| TQM / prod tech | 160k/400k | hold | rejection rates still at base; no evidence more spend accelerates |
| Raw material orders (P2 delivery) | — | **order LESS** | lower production → less consumption; also dodges +20% price + helps 200k cap. Check cap interaction w/ already-locked P0 orders. |
| Bought-in | 5k/5k/0 | hold | consistent with not expanding |
| Factoring | no×4 | hold | last resort (prof) |
| FX fixing | no/yes/yes/yes | hold | no directional FX view; China revaluation risk favors keeping the hedge |
| LT loan / deposit | 0/0 | hold | cash 7.9M, D/E 107.5% not urgent; recheck after cost hit |
| Market research | yes×all | keep buying all | proved its worth (the +20% warning); cheap vs swings predicted |

## E. Must-do before submit (per professor's Phase-1 feedback, now baked into our process)
- [ ] Build the **P&L + liquidity projection** (incl. 40% tax, the +20% raw-material cost, raw-material storage-cap risk) BEFORE finalizing.
- [ ] **Maker-checker**: a second team member verifies entered numbers vs this brief, especially sales-branch budgets per market (an entry error there zeroed a market for another team in Phase 1).
