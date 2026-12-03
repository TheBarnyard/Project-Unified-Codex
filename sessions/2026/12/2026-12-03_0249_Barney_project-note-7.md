---
type: session
date: 2026-12-03
time: 02:49 (UTC)
member: Barney
ai: Claude (claude.ai project thread "Write Project Notes 7")
topics: [reports]
status: done
pages_applied: yes
transcript: none
---
# Project Note 7 (weeks 13-15, 2026-11-16 to 2026-12-02)

## Goal
Project Notes 7 as a downloadable PDF covering everything since PN06 (which ended 2026-11-15).

## What happened
- Wrote PN07 from the PUC sessions 2026-11-16 to 2026-12-02 and the project threads: triple RL v2i (dead end) and v2j follow-the-plan (18/20 [SIM]); a18 four lanes under 18 m/s^2 (decision 0005); PythonMaster3_triple.py + fake rig; TX3 check; NewArms estimates vs 11-04 fit; aluminum what-if then the real arm 1 and three-arm model; fine /8 timing and the 2026-11-30 ~1 s lag runs; TripleRig_A18 balance/swing-up and the first triple swing-up rig run; PendulumExcite3 (+hot) with GitHub push; ModelCheck_A18 fit; Gate 2.5 slides, falling-arm PDF, Showcase.
- Four tables (RL lanes, arm values Nov 20 vs Dec 2, new-arm rig program sim results, model prediction error). Built from the PN06 docx (styles, header PN07). Files in Barney's Claude project files `PN07/` (docx, PDF, `build/`: head.py + body.py + tail.py -> build.py); not in a repo. 5 pages plus a sources page.
- Build fix: the PN06 table helper kept the template's 4th column on 3-column tables; PN07's head.py trims extra columns.

## Findings
- None new.

## Changed
- PUC: this file only.

## Open questions and next steps
- None from this session.

## Update 04:35 UTC
- Barney asked for at most 3 pages. Added `PN07/PN07_Ryan_Barney_short.docx` + `.pdf` (3 pages incl. sources, 2 tables: arm values, model error; build `build/body_short.py` -> `build_short.py`). The 6-page version is kept.
