---
type: session
date: 2026-11-30
time: 18:06 (UTC)
member: Barney
ai: Claude project thread
topics: [arms-and-model, swing-up, triple-balance, rl]
status: wip
pages_applied: yes
transcript: none
---
# Aluminum arm 1 (6061) model, script options, retune vs retrain

## Goal
Barney: "let's say arm 1 was machined out of 6061 extruded aluminum (the other parts still 3D printed, just the main arm part). Create that as aluminum arm 1. Should I change my values in code or retrain?" Hypothetical, maybe real soon (photo of 6061-T6511 ASTM-B221 bar stock).

## What happened
- Mass properties from the team STL `arm_1_3dp` (NewArmModel_v2/mass_properties.json: 51 445 mm³, CoM 99.74 mm, k² 4163 mm²) at 2.70 g/cm³, solid, swapped into Barney's 2026-11-20 arm 1 (which has the bar as a uniform 34.5 g rod 0-200 mm). Tool `DoubleSwingUp_Alu/tools/alu_values.py`.
- Double: `PythonMaster2_swingup_V2b_D_Alu.py` = copy of the Fine script + `--model alu` (new values + swap) and `--model alufit` (11-04 fit + swap, fit's absolute J1 taken as 0.01205 kg m²). Default `new` = Fine. 7 plans re-made with `--plan` (continuation), each < 70 s.
- Triple: `PythonMaster3_triple_Alu.py` = copy of NewArms triple + `--arms alu`.
- Single: no copy. `PythonMasterUpExpClaudeImproved*` re-fits its model from the IDENTIFY swing period each run, and the aluminum arm 1 alone swings at 0.831 s vs 0.856 s, so nothing to change.

## Findings
- Aluminum part 138.9 g (printed 34.5 g, +104.4 g). Arm 1 269.8 g, CoM 142.2 mm, I about CoM 1.1305e-3 kg m², I about pivot 6.588e-3; hanging period 0.831 s (printed 0.856 s) [SIM, from STL].
- Ratios: new 5.210/3.026/0.689/0.605 -> alu 5.401/2.691/0.613/0.538 (P1/P2/J2r/H); fit 5.225/2.015/0.451/0.403 -> alufit 5.415/1.792/0.401/0.358. Arm 2 terms drop 11 % because J1 grows 12 %.
- Twin, double [SIM]: unchanged script + old plans on aluminum arms 0/26 attempts clean, 0/35 rig radio (aborts 35-37 deg off the plan ~3 s). Re-planned alu: 4/4 clean first try, rig radio 12/58 (21 %) vs printed baseline 8/50 (16 %). alufit: 4/4 clean, 4/16 rig radio.
- Fake rig, triple balance [SIM]: `--arms alu` holds 6/6; unchanged values fail 6/6 (angle-limit fault ~0.4 s after release).
- Motor [estimate]: moving mass 1.498 -> 1.603 kg (+7 %), so the 16-18 m/s² stall level becomes ~15-17 m/s² at the same force. The re-made plans ask no more belt force (peak 11-19 N vs 13-22 N).
- Answer to Barney: changing values is required and enough for the planned/LQR controllers (LQR gains are recomputed from the values at start; swing-up plans must be re-made, done). MuJoCo RL policies were trained on the printed arm's MJCF: update arm 1 there and retrain or warm-start fine-tune [HYP, not tested; a 12 % ratio change broke every fixed plan in the twin]. For the triple swing-up v2h route, re-plan + re-imitate takes minutes.

## Dead ends
- None.

## Decisions
- None by the team. Aluminum arm is hypothetical.

## Changed
- Code: TheBarnyard/ChatGPT-Pendulum-Project branch `claude/project-thread-ms2z89`, `DoubleSwingUp_Alu/` and `TripleBalance_Alu/` (code commit 309f53d; READMEs next commit). Copies in Claude project files `DoubleSwingUp_Alu/`, `TripleBalance_Alu/`. No originals changed.
- Firmware flashed: none. Wiring or hardware: none. Run logs: none.

## Open questions and next steps
- If the arm is made: weigh it, measure CoM (knife edge) and hanging period; machined shape may differ from the STL (stock thickness, pocket). Mass of the bar scales with thickness.
- Arm 2 model (open question 25) still decides `alu` vs `alufit`.
- Watch cart stalls: ~7 % less acceleration margin.
