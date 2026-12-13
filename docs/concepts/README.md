# EMB alternative concept sketches (Member 3 — ACT-04)

Detailed, labelled side-view sketches for the three off-the-shelf actuator concepts.
Use the **PNG** files in the proposal/report; commit the **SVG** files to GitHub
(sharp at any size, easy to edit).

| File | Concept | Verdict |
|---|---|---|
| `concept_A_direct_ball_screw` | BLDC → GP52C planetary gearbox → ball screw + nut → guided pad carrier → pad → rotor | **Selected** |
| `concept_B_screw_lever_linkage` | Smaller BLDC → gearbox → ball screw + nut → link → pivoted lever → pad carrier → pad → rotor | Rejected — backlash/friction risk |
| `concept_C_worm_lead_screw` | BLDC → worm gearbox → trapezoidal lead screw + bronze nut → pad carrier → pad → rotor | Rejected — too slow, stick-slip |

Chain in every sketch: **Motor → Gearbox → Screw → Pad → Rotor**
(nut, carrier, linear guide and bearings support the screw element).

## Concept A — Direct ball screw (recommended)
- **How it works:** Motor turns the gearbox; the ball screw drives the nut, pushing the guided pad carrier straight into the rotor. Same architecture as all four reference papers (Zhao 2021; Li et al. 2021; Park 2025; Li & Jiang 2024).
- **Advantage:** Shortest, stiffest load path — best force accuracy and fastest response, easily meeting the <95 ms gap step and 0.05 mm kiss-point targets.
- **Disadvantage:** Needs a precision ball screw and bearing supports; screw axis must stay coaxial with the pad centre or the pad wears unevenly.

## Concept B — Ball screw + lever linkage
- **How it works:** Screw pushes a connecting link at the long end of a pivoted lever; the lever rotates about a fixed fulcrum and its short arm drives the pad carrier, multiplying force.
- **Advantage:** Smaller, cheaper motor can reach the same peak force; more compact packaging.
- **Disadvantage:** Pins/links/fulcrum add backlash and friction — threatens 0.05 mm kiss-point accuracy and <95 ms response; hardest to align without machining.

## Concept C — Worm-drive lead screw
- **How it works:** Self-locking worm gearbox drives a trapezoidal lead screw; bronze nut pushes the guided pad carrier. Holds position with power off (cannot be back-driven).
- **Advantage:** Cheapest parts, most tolerant assembly; holds gap setting unpowered.
- **Disadvantage:** Low efficiency/high friction — slow, unlikely to hit <95 ms; stick-slip harms force control and kiss-point detection.

> Note: `concept_B_screw_wedge_lever.*` is an earlier superseded draft of Concept B — use `concept_B_screw_lever_linkage.*`.

## GitHub
Copy into the repo under `docs/concepts/` and commit, e.g.:
`ACT-04: Member 3 detailed concept sketches A/B/C (SVG+PNG) with captions`
