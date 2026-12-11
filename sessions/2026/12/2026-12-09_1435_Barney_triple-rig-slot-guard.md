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

## Rig results 2026-12-09 15:35-17:58 (Barney at the rig, Claude reading pushed logs)
- Logs: ChatGPT-Pendulum-Project branch `rig-logs`, folder `triple_1209/` (64 CSVs, pushed by the new `TripleRig_1209/push_logs.py`, same token file as PendulumExcite3).
- First swing-up: angles frozen at hanging while the cart moved and the arms swung (video). Pi reboot + reset button on each XIAO fixed it (same as 2026-11-30). Later, after another reset, slot 1 was 0 % received until the transmitters were powered again; `AngleDiag3.py --raw` added (2935cd6) [HW].
- Balance runs fell after 0.5-1.7 s with a growing arm-1 wobble (~0.6 s period) [HW].
- Joint 3 hanging reading crept one way 422 -> 153 counts (~6 deg) over the session and joint 2 jumped 1.7 deg once: hub/magnet slipping [HW, cause HYP]. Barney told to tighten and add marker lines.
- Swing-ups (A18 plan) followed the plan within 1-3 deg for 1.5 s, then aborted 3.44-3.97 s. Without `--fine-timing` the cart sat at 0.831 m/s: the next /64 timer step (0.890 m/s) needs 5.9 m/s^2 in 10 ms, above the push cap there (2.7). `--top-speed`/`--speed-max` flags added (3452eb3); `--top-speed 1.5` reached 0.96 m/s and still aborted, so speed was not the fix. With `--fine-timing --speed-max 1.3-2.0` best 3.86-3.93 s [HW].
- Weighted runs (from 172940): extra battery velcroed on arm 3 (first ~half), then other unknown weights. Best 173832 at 3.97 s. Each CSV's `config` row stores the flags used.

## Follow-up 2026-12-11 (Claude, before Barney's next rig session)
- Fit of the 38 unweighted swing-up logs (1098 half-second windows, held-out half): 12-03 fitted model median error 0.5 s ahead 0.95/1.06/1.65 deg vs CAD a18 1.77/2.04/2.16; a refit (Pg 5.137/3.628/1.529, H22 0.864, H33 0.402) is no better -> the rig = 12-03 fit [HW]. Real arm 3 has ~9 % less gravity torque than CAD (Pg3 1.53 vs 1.67).
- Fit of the 9 battery-weighted runs: Pg3 1.876, H33 0.512, Pg2 3.80, H22 0.907 (= fit + ~25 g at the tip of arm 3); CAD fits them better than the 12-03 fit. So the weight moved the rig toward (past) the A18 plan's model, which is why those runs got further [HW fit].
- New plan `triple_swingup_rigfit_5.0s_cm0.10.json` = train-loop plan t20_h_e30 (12-03 fitted model, 5.0 s, 0.2 m, 0.7 m/s, peak 9.4 m/s^2) converted by `tools/make_pi_plan_from_loop.py`. Swing-up copy flags `--any-model`, `--swing-disturbance`. Commit 795a246 (install tested).
- Fake rig `RADIO_1209` (matches 12-09: ~4 % unusable/arm, age p50/p90/p99 2-3/7/14-16 ms), `--fine-timing --speed-max 1.5` [SIM]:
  - A18 plan vs fitted-model truth 0/4 (fails ~3.6 s, like the rig); vs weighted truth 0/10 at `--swing-disturbance 1.0` (fails 3.8-4.5 s, like 173832).
  - Rigfit plan + `--swing-disturbance 1.0`: fit truth 9/16; + arm-1 dry friction 0.0024 N m 16/30 (cm0.25 plan 19/30, 0.0035 N m 2/10); ideal radio 10/10. Lower observer disturbance (3 -> 1) was the only gain setting that helped.
  - Dead ends [SIM]: accel cap 12 or 10 (2/10 each), abort 60 deg (no recovery), `GATE` (21/30 vs 19/30, noise), SWING_TIMING_NOISE_MS 1 or 4, STALE_AGE_MS 20, no stale skip, no age correction, NOMINAL_AGE_MS 5, RADIO_LATENCY_MS 3, swing-disturbance 0.75 with cm0.25 (8/20).
- Sent to Barney: install 795a246, run `--no-slot-check --fine-timing --speed-max 1.5 --any-model --plan triple_swingup_rigfit_5.0s_cm0.10.json --swing-disturbance 1.0` with NO extra weight; tighten joint 3 hub; charge TX batteries; rerun on abort.
- Code: ChatGPT-Pendulum-Project `claude/project-thread-elr64e` `TripleRig_1209/` 3452eb3, 2935cd6, 795a246. Sim helpers (local, not pushed): `tools/fake_rig.py` TRUTH `wt`, `fitc`, `plant_accel` with dry friction.
- Auto-push (Barney asked 2026-12-11): balance and swing-up copies start `push_logs.py` in the background when they end (also after Ctrl+C/abort), output `run_logs/push_last.log`, retry at the next run, `--no-push`; push lock. Commit 12dd465 = current install pin. Tested with a mock GitHub API [SIM].
- Next: rig result of the rigfit plan; remaining sim failures are radio gaps near the catch (3.8-4.3 s).
