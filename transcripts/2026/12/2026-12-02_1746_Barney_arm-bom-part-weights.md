# Transcript (condensed): arm parts, three-arm model, triple rig scripts, excite logs and rig-mode RL, 2026-12-02/03

Session file: [sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md](../../../sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md) (all numbers and commits are there).

**Barney:** Grams per unit and qty x unit for each purchased part on the arm BOM, set screws ignored.
**Claude:** Table of every part with sources and tags; then checked Barney's compiled arm 1 table.

**Barney:** Detailed MuJoCo model of arm 1 with the 6061 body and every part (PLA prints, screws, velcro ties). Then: arms 2 and 3 are ABS prints with arm 1's hub kit, arm 3 without shaft/collars/magnet.
**Claude:** Aluminum arm 1 model rev 2 from the CAD, then the three-arm model (links 144.6/146.8/160.0 g) with MJCF and viewer.

**Barney:** Four triple RL trainings at once, balance then swing-up; a rig policy must never exceed 18 m/s^2 cart acceleration.
**Claude:** RL a18 folder, four lanes (cap, accel, penalty, gentle), pass needs <= 18 m/s^2.

**Barney:** Pi code for triple balance and triple swing-up on the new arms by 16:30, with the Arduino sketch.
**Claude:** TripleRig_A18 (balance 14/16 on the fake rig; swing-up catches only with an ideal radio), install commands. Then TX1 reflash commands after the XIAO swap.

**Barney:** First triple swing-up stops on "angle 3"; raise the gap limit to 30 frames.
**Claude:** `--max-gap` 30 in the swing, gap_report.py.

**Barney:** An excitation program for 3 arms that logs and auto-pushes to a GitHub Claude can read; then a much more energetic one; then one with only an acceleration limit.
**Claude:** PendulumExcite3 (push to rig-logs, token stays on the Pi), `_hot`, `_accel`; first hot run checked against the a18 model (6/9/9 deg off); pump starter fix after the accel run sat still.

**Barney:** All logs are pushed. Read them in as much depth as possible: how the pendulum actually moves vs the prediction, every time the motor dragged and why; make another 4-lane training with this knowledge; quickly give me the desktop code to collect the turbo6 results.
**Claude:** Sent the turbo6 report command. Found the receiver slot swap (slots 1, 2, 3; scripts read 1, 3, 2), which explained the 6-9 deg "model error"; fixed the triple scripts (fcb0ec5). With the right slots the CAD model is 0.6/0.6/0.7 deg off 0.5 s ahead, a fit 0.23/0.28/0.44. The cart follows to 8-9 m/s^2, fails above about 11 N or 0.65 m/s and never catches up, half the November force: pulley set screw or belt suspected [HYP]. Built rig mode into the simulator, a new 5.0 s plan inside the motor envelope (5 of 8 in the rig sim, old plans 0-2 of 8), and RL_Triple_Rig with lanes env, accel, free, robust; report as a Claude Doc; Pi reinstall commands for the slot fix; advised not to run the A18 swing-up as is (commands up to 10.5 m/s^2).

**Barney:** (uploads the first rig-lane report and policies) Also remember the max acceleration is 18 not 8. Fix the training and give me a code to run it.
**Claude:** Read the report: no balance lane passed in 2M steps, every episode fell within about 0.45 s at the 8 m/s^2 limit; even the LQR catches only 2 of 24 of those starts. Switched the training to a 17.5 m/s^2 clamp (the 18 rule with timer margin), a November-strength drive and +-0.03 rad balance starts (commit 38c7887), checked in the cloud (learns faster than the first run, not passing by 100k steps), sent the pinned PowerShell command, and flagged the slip checks and a calibration-drift finding.

**Barney:** Update me on what you're doing and if I should be waiting on something.
**Claude:** No need to wait; keep rig18 running. In the cloud, found why rig-mode RL is slow (estimator noise times the policies' high gains, and calibration offsets); a balance LQR with the averaged cart position copes. Built copy lanes as a backup (`python lanes4.py --imitate`, commit 1119ed7): balance copies 18-19 of 24, swing-up copies 30-34 of 40 new starts [SIM].

**Barney:** Code to give you the logs while it's still running. (Then uploads the rig18 report and policies.)
**Claude:** Report + policies command (safe while training). rig18 failed: no balance lane passed in 2M steps (best hold 1.9 s), 0/24 on new starts in the cloud, swing-ups 0 % upright. Stop it and run the copy lanes (`python lanes4.py --imitate`).

**Barney:** (uploads the rig18i report)
**Claude:** The copy lanes worked on the desktop in about 17 min: balance 16/20, swing-up 19/20 for both lanes [SIM]. Next would be a Pi script for them, after the cart drive check; asked for the policies zip.

