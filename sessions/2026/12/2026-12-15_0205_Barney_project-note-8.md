---
type: session
date: 2026-12-15
time: 02:05 (UTC)
member: Barney
ai: Claude (claude.ai project thread "Write Project Notes 8")
topics: [reports]
status: done
pages_applied: yes
transcript: none
---
# Project Note 8 (weeks 16-17, 2026-12-03 to 2026-12-14)

## Goal
Project Notes 8 covering everything since PN07 (which ended 2026-12-02), same format and length as PN07.

## What happened
- Wrote PN08 from the PUC sessions 2026-12-03 to 2026-12-14 and the project threads: triple rig log analysis 12-03 (slot swap 1,3,2 -> 1,2,3, fitted model, cart falls behind at speed); RL_Triple_Rig rig-mode lanes (8 vs 18 m/s^2, rig18 failure causes, x_lp LQR, rig18i copy lanes); automated train loop rounds 1-14 (L007, L014, start-offset sweep); rig handoff zip; TripleRig_1209 slot guard, 12-09 rig results, 12-11 fit + rigfit plan, log auto-push; Gate 3 slides 20/25/26, 1440p/1000 fps render, local render kit, sim-over-rig ghost overlay video.
- Four tables (model error CAD vs fit, cart pulse fail rates, train loop rounds, rigfit plan sim results). PN07 says the a18 model was 6/9/9 deg off with joint 3 worst; PN08 states this was the slot swap.
- Built from the PN07 docx (styles, header PN08). Files in Barney's Claude project files `PN08/` (docx, PDF, `build/`: head.py + body.py + tail.py -> build.py); not in a repo. 6 pages incl. sources.
- Build fix: the table template is now the PN07 table with the most columns (tables[0] had 3, so 4-column tables lost a column).

## Findings
- None new.

## Changed
- PUC: this file only.

## Open questions and next steps
- None from this session.

## Follow-up
- Barney asked for max 3 pages: `PN08/PN08_Ryan_Barney_short.docx` (+ PDF, build/build_short.py), 3 pages incl. sources, 3 tables (model error, train loop rounds, rig-fit plan sim). The 6-page version is kept.
