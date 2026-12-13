# ACT-04 Supporting text — decision matrix & sizing (Member 3)

*Companion to `decision_matrix_and_sizing_v2.xlsx` and the Concept A/B/C sketches in this folder.
Hand this text (or the GitHub link) to Member 1 for the proposal. All numbers below are computed
in the workbook's **Sizing calcs** sheet from the maxon HT 76 S (934887) and GP 52 C (223089)
datasheets in the project folder — change an input there and these headline figures update.*

## Weighted decision outcome

| Concept | Weighted total (of 5.00) |
|---|---|
| **A — Direct ball screw** | **4.25 ★ selected** |
| B — Screw + lever linkage | 2.85 |
| C — Worm + lead screw | 3.65 |

Weights: force capability 20% · response speed 20% · kiss-point precision 15% · cost 15% ·
Sri Lanka lead time 15% · no-machining assembly 15%.

## Selection rationale (ready to paste into the proposal)

Concept A (direct ball screw) is selected. It is the only concept that satisfies all three
simultaneous hard requirements from the REQ set — (1) ≥300 N clamping force with margin,
(2) <95 ms gap step with fast force modulation for ABS, and (3) <0.05 mm kiss-point detection —
using only catalogue parts bolted to an aluminium-extrusion frame. It is also the architecture
validated in all four reference papers (Zhao et al. 2021; Li et al. 2021; Park et al. 2025;
Li & Jiang 2024), de-risking the Weeks 4–7 simulation work.

Concept B (screw + lever linkage) is rejected. Its 3:1 lever multiplies force but divides pad
speed by the same factor — ~116 ms for the 0.25 mm step at nominal motor speed, missing the
95 ms target. Worse, GP 52 C backlash (~1.0°) plus pin clearances, amplified by the lever, put
pad-position scatter at the kiss point beyond the 0.05 mm budget. It would also need fabricated
lever parts, conflicting with the zero-custom-machining constraint.

Concept C (worm + trapezoidal lead screw) is rejected despite the lowest cost and easy force.
Its thread is self-locking (lead angle ≈5.2° < friction angle ≈6.8° for steel/bronze): the drive
cannot backdrive, so clamping force cannot be released quickly — incompatible with the ABS
override/modulation duty, where force must fall and reapply in milliseconds. Stick-slip friction
also makes the final approach to the kiss point jump unpredictably.

## Sizing headline figures (Concept A, nominal operating point)

- Screw torque needed for 300 N: **0.27 Nm** (5 mm lead, η = 0.90) — motor-side ≈ **0.008 Nm**
  through 43:1 (η_g = 0.75), i.e. about 1% of the motor's 0.883 Nm nominal torque.
- Gearhead-limited theoretical force: **≈32 kN** (30 Nm continuous GP 52 C limit) — so the rig is
  practice-limited to ~300–400 N by the frame and the 50 kg (≈490 N) load cell, as intended.
- Gap step (0.25 mm): **≈39 ms** at nominal motor speed (3330 rpm), **≈31 ms** at no-load speed —
  both inside the 95 ms target with >2× margin.
- Because force margin is ~40×, the ratio can be traded for speed after Member 1's ACT-06/07
  simulations (e.g. 12:1 single stage → ~14 ms step). Freeze the ratio only after sims.

## Critical design rules carried into CAD (ACT-17) and BOM (ACT-05)

1. **Never carry screw thrust through the GP 52 C output.** Axial play is max 0.3 mm above 5 N and
   max dynamic axial load is 200 N. Use a separate thrust bearing block (BK12/BF12 style) so clamp
   reaction goes screw → bearing block → frame. This decides whether 0.05 mm kiss-point is achievable.
2. **Measure position at the screw/pad, not the motor.** GP 52 C backlash ≈1.0° at output — flag
   for Member 1's ACT-06 estimator (cf. Li et al. 2021).
3. Order the ball screw set in Week 3 (import lead time 2–4 weeks); motor and gearbox CAD/datasheets
   are already in the project folder.

## Sources

- Motor: maxon EC frameless HT 76 S datasheet, part 934887 — `Excisting CAD Models/Brushless DC drive motor/`
- Gearhead: maxon GP 52 C datasheet, unit 223089 (43:1, 3-stage) — `Excisting CAD Models/Planetary Reduction Gearbox/`
- Targets: ME3060 roadmap G-2/G-4/G-5, ACT-06/07; Member 1 REQ definitions (ACT-02)
- Efficiencies (adjustable inputs in the workbook): ball screw 0.90, trapezoidal screw 0.30, worm 0.65

## GitHub

Upload to the repo under `docs/concepts/` together with the sketch PNG/SVG files.
Suggested commit: `ACT-04: Member 3 weighted decision matrix + actuator sizing`
