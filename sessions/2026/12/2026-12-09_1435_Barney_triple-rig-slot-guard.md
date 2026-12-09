---
type: session
date: 2026-12-09
time: 14:35 (local)
member: Barney
ai: Claude project thread
topics: [triple-balance, triple-swingup, receiver, arms-and-model]
status: wip
pages_applied: yes
transcript: none
---
# Triple rig prep: best balance + swing-up copies with a slot guard, start-angle limits

## Goal
Barney back at the rig 2026-12-09 ~15:35 for triple balance and triple swing-up: best Pi-ready versions, protect the scripts from reading the wrong receiver slots, adjust the angle diagnostic, and how far off upright balance can start.

## What happened
- Checked train-results (paused since 2026-12-05, best L014 is RL with no Pi runner) and the branches: newest Pi-ready triple scripts are TripleRig_A18 at fcb0ec5 (slots 1,2,3).
- New copies `TripleRig_1209/` (ChatGPT-Pendulum-Project `claude/project-thread-elr64e` commit 53c0061; project files `TripleRig_1209/`; Pi `~/Desktop/TripleRig1209`, pinned `install.sh`, tested): `PythonMaster3_triple_1209.py`, `PythonMaster3_swingup_1209.py`, `AngleDiag3.py`. Originals untouched.
- Slot guard: before the hanging calibration, motor off: (1) hanging still, each slot >= 80 % valid and < 1.3 deg spread, else refuse (flip-flop = two TX on one SENDER_ID); (2) hold arm 2, swing arm 3 -> joint-3 slot (>= 8 deg and >= 3x others); (3) hold arm 1, swing arm 2 -> joint-2 slot; the rest = arm 1. Uses the found slots, prints `!!!` if not 1,2,3, saves `slot_map_last.json`. In the run loop a one-frame jump > 45 deg is treated as missing. `--no-slot-check` skips.
- AngleDiag3: same slot assignment (last slot check or `--find`), one line per 0.5 s in the `--check` layout + per-arm miss % and jump count, `FLIP!` flag.

## Findings
- Balance start tolerance, `PythonMaster3_triple_A18` controller on tools/fake_rig.py, rig radio, noise 2 counts, stall 18 m/s^2, a18 truth, 2-3 seeds [SIM]: arm 1 alone (stack in line) holds to 4 deg (6 deg 1/4); joint 2 bend 1.5 deg holds, 1.75 falls (3/3); joint 3 bend 1 deg holds, 1.25-1.75 deg 4/6; whole straight stack tilted 4 deg holds, 5 deg 1/3. Rule: arms 2/3 in line within ~1 deg, stack lean up to ~3-4 deg. Agrees with the 2026-12-05 RL-env sweep (~97 % within +-1.15 deg per joint).
- Balance copy with guard (`--no-slot-check`) 4/4 held 20 s on the fake rig; guard on fake packets found 1,2,3 / 1,3,2 / 3,1,2 and refused flip-flop and unclear nudges [SIM].

## Decisions
- Swing-up for today = A18 swing-up copy (only Pi-ready one), run after balance; expected to fail (commands up to 10.5 m/s^2 vs cart following ~11 N, open question 30/32). Barney told.

## Changed
- Code: TheBarnyard/ChatGPT-Pendulum-Project `claude/project-thread-elr64e` `TripleRig_1209/` 53c0061.

## Open questions and next steps
- Rig results of the slot check (does it find 1,2,3?) and balance runs.
- Pi runner for the L014 swing-up / x_lp balance LQR is still missing.
