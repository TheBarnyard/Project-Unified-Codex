---
type: debug
status: likely-fixed
opened: 2026-12-04
by: Ryan (Claude)
subsystems: [arms-and-model, pi-control]
---
# Rig-mode RL learns triple balance slowly

## Symptoms
- First `RL_Triple_Rig` run on Barney's PC (prefix `rig`, 8 m/s^2 envelope): no balance pass in 2M steps (that part was the impossible starts, see [gotchas](../gotchas.md)).
- After the rig18 change (17.5 m/s^2 clamp, healthy drive, +-0.03 rad starts) the cloud check still held only 0.4-0.6 s at 60-100k steps, while the ideal sim passes balance at about 100k [SIM].

## Tests and results
Cloud, CPU, 8 envs, 4 gradient steps, batch 256, accel lane unless noted [SIM], 2026-12-04 (Ryan/Claude):
- Switching rig parts off: the rig core (drive, slip, latency, timer, stalls, model spread) with the sensing chain and calibration off holds 7 s at 120k steps; full rig mode 0.4-0.7 s.
- `RigObserver` s=20 (env default) leaves about 0.07 rad/s rms rate noise on arm 3; s=5 gives 0.011-0.04 rad/s with no bias under model spread. RL policies use 2-4x the LQR's gains (arm-3 rate gain 120-320 m/s^2 per rad/s), so the noise alone saturates the 17.5 m/s^2 clamp. The ideal-sim policy run in rig mode without calibration error: 0/12 at s=20, 6/12 at s=5.
- Calibration error +-0.25 deg per joint: balance LQR (plan_expert gains, command weight 2) 12/24 strict vs 19/24 with exact calibration. Joint 3 is worst: cart steady state -106.5 m/rad x its offset (0.25 deg -> 0.46 m).
- LQR with the step count low-passed over 4 s as a 9th state (LQI-style, Bryson 0.05 m; gain in [params](../params.md)): 19/24 with the calibration error; command weight 1: 15/24. Planned swing-up then this LQR: 13/16 strict (12/16 without). Hard rig worlds: balance 6/24, swing-up 2/16.
- Swing-up catch: plan_expert's TV-LQR (cart weight 0.25 m) lets the cart drift 0.1-0.25 m off the plan at 4-5 s into the 0.36 m stop; cart weight 0.10 m: 34/40 new starts vs 26/40.

## Ruled out (dead ends)
[SIM], 2026-12-04:
- RL with s=5 or with the averaged-position input: no speedup by 120k steps.
- Ideal-sim policy fine-tuned in rig mode: 1.1 -> 0.45 s holds in 20k steps.
- 8 gradient steps / batch 512; target entropy -2.1.
- Slow trim of the joint-3 reading: the walk into the rail takes 0.8-2 s.
- SAC fine-tune of a DAgger copy: return 658 -> 38 within 10k steps (the November swing-up copy did the same, even with a critic warm-up).
- Post-plan LQR weight sweeps for the swing-up: no change.

## Cause and fix
Cause [SIM]: the sensing chain (estimator rate noise multiplied by the policies' high gains) plus calibration offsets that fixed-gain balance cannot reject.
Fix in the training: copy lanes, `python lanes4.py --imitate` (`imitate_rig.py`, ChatGPT-Pendulum-Project commit 1119ed7), DAgger-copy the LQR+x_lp and the planned swing-up (TV-LQR cart weight 0.10 m) with `RigObserver` s=5 and the averaged position as an extra input. Strict test on new starts: balance copies 19/24 (env) and 18/24 (accel), swing-up copies 34/40 and 30/40; the controllers 19/24 and 34/40.
For the Pi LQR scripts: add the x_lp state and calibrate each joint well under 0.25 deg ([open question 33](../open-questions.md)).

## Next
- ~~Barney's desktop rig18 report: does plain rig-mode RL pass with the desktop layout (cuda,64,8,4096)?~~ Answered 2026-12-04 by [session](../sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md): no. 2M balance steps per lane, best hold 1.9 s (accel), 0/24 on new starts for all 4 lanes; swing-ups 0 % upright at 3.7-3.9M steps.
- ~~Desktop run of the copy lanes (`python lanes4.py --imitate`).~~ Done 2026-12-04: balance 16/20, swing-up 19/20 final checks for env and accel (about 17 min on CPU).
- A Pi runner for the copy policies, or a Pi balance LQR with x_lp, then a rig test [HW], after the drive slip fix ([debug](2026-12-03_cart-falls-behind-at-speed.md)).
- Measure the joint calibration (open question 33).

## Files
- ChatGPT-Pendulum-Project `claude/project-thread-7c7u79` `RL_Triple_Rig/`, commit 1119ed7: `engt481_rl_triple_rig.zip` (sha256 05becb4c...6cdc; README section "rig18i"), `rig18i_cloud_policies.zip` (88dcae72...166e).
- Project files `RL_Triple_Rig/` (same, plus `rig18i_env_swingup_copy.mp4`).
- Claude Doc https://claude.ai/artifact/Sc744WZPzJT4siRNkJWChP, section "Rig-mode training, 2026-12-04".
- [session](../sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md)
