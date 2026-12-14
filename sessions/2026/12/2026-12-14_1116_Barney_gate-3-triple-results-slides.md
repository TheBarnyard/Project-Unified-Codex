---
type: session
date: 2026-12-14
time: 11:16 (local)
member: Barney
ai: Claude project thread
topics: [reports, triple-swingup, arms-and-model]
status: wip
pages_applied: yes
transcript: none
---
# Gate 3 presentation: slides 25-26 (triple sim vs rig, interpretation) + MuJoCo triple swing-up video on the newest arms

## Goal
Fill slide 25 (Comparison of Results: triple sim vs real rig) and slide 26 (Interpretation / lessons learned) of `Gate 3 Presentation.pptx`, and give a MuJoCo video of the triple swing-up with the newest three-arm model (aluminum arm 1).

## What happened
- Edited copy only (original untouched): Claude project files `Gate3/Gate 3 Presentation_slides25-26.pptx`, builder `Gate3/make_slides_25_26.py`.
- Slide 25: 6-row table (arm model, balance, swing-up, angle radio, cart drive, joints; twin [SIM] vs rig [HW]) + bottom line. The old slide video (V2 arms, v2h render) was replaced by the new render.
- Slide 26: interpretation line + 6 lessons (fit model to rig, rig flaws in the simulator, plan then learn, actuator envelope, automatic slot checks, auto-pushed logs).
- Video `Gate3/triple_swingup_alu_arm1_sim.mp4` (9.5 s, 1920x1080): `RL_Triple_A18` `record.py --task triple_swingup --plan` (planned controller, 4.0 s plan) on the a18 triple MJCF (same masses as `ThreeArmModel/out/triple/triple_pendulum.xml`), with sky/floor/bench added to a render-only copy of the MJCF. Upright at ~3.5 s, held to the end; cart max 1.17 m/s, cmd accel max ~6 m/s^2 [SIM, ideal sensing].

## Findings
- No rig logs after 2026-12-09 on `rig-logs` (the 12-11 rigfit-plan run results are still not pushed), so slide numbers use the 12-09 runs and the 12-11 analysis [HW].

## Changed
- Files only (Claude project files `Gate3/`). No code.

## Open questions and next steps
- If the 12-11 rigfit-plan runs happened, push their logs and update slide 25's swing-up row.
