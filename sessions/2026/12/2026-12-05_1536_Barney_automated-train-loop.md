---
type: session
date: 2026-12-05
time: 15:36 (UTC)
member: Barney
ai: Claude (claude.ai project thread "Automate the RL training loop")
topics: [arms-and-model, train-loop]
status: wip
pages_applied: yes
transcript: none
---
# Automated RL train loop: PC runner + Claude rounds

## Goal
Barney: automate the train-analyze-improve cycle. The PC runs trainings, a report and logs are pushed
automatically, Claude analyzes, changes the training, queues the next run and picks when to check back (1-24 h),
with pause features and a safety stop that protects the PC and network. Cost: nothing beyond the Claude plan + free GitHub.

## What happened
- Wrote `runner/runner.py` (stdlib only) and pushed it with the job protocol to `TheBarnyard/ChatGPT-Pendulum-Project`
  branch `train-queue` (commit 6ed8123). Results go to branch `train-results`. Copy in Claude project files `TrainLoop/`.
- Barney then asked for a safety stop for overheating or other issues: added the watchdog and HALT
  (see [subsystems/train-loop.md](../subsystems/train-loop.md)).
- Tested offline with a mock GitHub API backed by a bare git repo (`TrainLoop/mock_github.py`): smoke job,
  progress push, time cap (train.py saved as "paused", resumable), Claude emergency halt (runner closed, refused
  to start until --resume), PAUSE, Ctrl+C [SIM].
- Cloud sessions can push `train-queue` with plain `git push` (git-data API from the cloud is still 403).

## Findings
- In the cloud, mujoco 4.1 import needs `MUJOCO_GL=disable` (EGL missing); Windows is unaffected.

## Decisions
- Barney 2026-12-05: Claude decides the check-in schedule itself; Barney says pause/stop in chat.

## Changed
- Code: ChatGPT-Pendulum-Project `train-queue` 6ed8123 (runner 2026-12-05.1, jobs 0001_smoke, 0002_baseline).

## Open questions and next steps
- Barney: token + setup on the PC, then start the runner. First Windows run not yet seen.
- After 0002_baseline: start improving the copy lanes / training round by round.

## Loop rounds (autonomous, Barney away)
- 12:00 local: runner 2026-12-05.3 working on Barney's PC after a fix (repo check URL had a trailing `/`; GitHub 404). Smoke test OK: CUDA RTX 4060, 726 st/s at cuda,64,8,4096 [SIM].
- Round 2 `0002_baseline` (10 min): rig18i copy lanes reproduced exactly as `L002`: balance 16/20, swing-up 19/20 final checks, env and accel [SIM].
- Round 3 `0003_teacher_search` (6 min, 10 workers): teacher variants in rig mode, strict test, search seeds 40000+ then holdout seeds 60000+ [SIM].
  - Balance: best `--x-lp-obs 3 --lqr-accel-cost 1.5` 160/192 holdout (83.3 %) vs current teacher 149/192 (77.6 %). 26 of 192 holdout starts fail in every variant tried: linear re-tuning is near its ceiling. All failures are falls with the command at the 17.5 clamp.
  - Swing-up: `--plan-cart-m 0.07` 96/128 vs 92/128 (noise level).
- Round 4 `0004_diag_copy` queued: copy lanes `L004` with those teachers, rig parts switched off one at a time + 25 m/s^2 clamp, and L002/L004 copies on the same 192/128 starts.
- Round 4 `0004_diag_copy` (18 min) [SIM]:
  - Copies on the same new starts (balance 192, swing-up 128): balance L002 env/accel 83.9/84.4 %, L004 83.9/83.3 % (copies beat their teachers' 77.6/83.3 %); swing-up L002 75.0/76.6 %, **L004 82.0/79.7 %** (`--x-lp-obs 3 --lqr-accel-cost 1.5 --plan-cart-m 0.07`). L004 = current best copy lanes.
  - Teacher diagnosis, one rig part off at a time (holdout): balance 83 % -> 94 % slip off, 87 % latency off, 90 % sensor off, 87 % model spread off, 99 % all off; a 25 m/s^2 clamp is worse (82 %; 96 % if slip is also off). Swing-up 75 % -> 95 % spread off, 93 % sensor off, 92 % slip off, 100 % all off. Drive slip is the main balance loss, model spread the main swing-up loss.
- Round 5 `0005_slip_aware` queued: jerk-limited and speed-dependent clamps for the teachers, lower clamps, swing-up TV-LQR angle/rate weights.
- Round 5 `0005_slip_aware` (7 min) [SIM]: a **lower teacher clamp** is the clearest win so far. Clamp 13 m/s^2 (instead of 17.5): balance teacher 224/256 holdout (87.5 %) vs 213/256 (83.2 %); swing-up teacher 150/170 (88.2 %) vs 125/170 (73.5 %); slip p95 1.4 mm vs 99 mm. Speed-dependent clamp 0.8 x 17.5 x (1-(v/1.5)^2) nearly as good (86.7/86.5 %); jerk limits alone help little (84 %). The 17.5 commands make the drive slip, and the lost steps corrupt the cart position estimate.
- Round 6 `0006_clamp_copy` queued: copy lanes `L006` with clamp 13 (loop copies `lanes4_loop.py` + `imitate_rig_loop.py --teacher-clip`; originals untouched), search clamps 8-13 + retuning at 12, test L006 on 192/128 new starts.
- Round 6 `0006_clamp_copy` (25 min) [SIM]: copies L006 (teacher clamp 13) on new starts: balance env/accel 85.4/84.9 % (L004 83.9/83.3), swing-up 82.8/**85.9 %** (L004 82.0/79.7). The copies still command 13.6-16.9 m/s^2 (p95), above their teacher's 13. Grid 6: clamp 12 + `--x-lp-obs 2 --lqr-accel-cost 1.5` is the best teacher in both tasks (balance 225/256 = 87.9 %, swing-up 153/170 = 90.0 %); 11 m/s^2 81 %, 10 m/s^2 76 % (too weak).
- Round 7 `0007_envclamp_copy` queued: the 12 m/s^2 clamp in the environment (`--env-a 12`, same limit for teacher and copy; Pi runner = envelope_clamp with A = 12), default DAgger (L007) and longer DAgger (L007b).
- Round 7 `0007_envclamp_copy` (32 min) [SIM]: **12 m/s^2 clamp in the environment (`--env-a 12`) makes the copies match their teachers.** New starts: balance L007 env/accel 86.5/86.5 % (192; teacher 87.9 %), swing-up L007 env 91.4 %, L007b accel 92.2 % (128; teacher 90.0 %). Final checks 18/20 balance, 20/20 swing-up (rig18i baseline 16/20, 19/20). Commanded accel p95 12.1 m/s^2, no slip failures. Longer DAgger (L007b: 80 episodes/round, 24 test, 14 rounds) did not help balance. Command: `python lanes4_loop.py --imitate --prefix L007 --x-lp-obs 2 --lqr-accel-cost 1.5 --plan-cart-m 0.07 --teacher-clip 12 --env-a 12` (loop copies on train-queue jobs/0007_envclamp_copy/files). A Pi runner for these must use envelope_clamp with A = 12 and x_lp tau 2 s.
- Round 8 `0008_diag12_hard` queued: rig parts off at 12, and L007 copies in 'hard' worlds and with the weak 12-03 drive.
- Round 8 `0008_diag12_hard` (10 min) [SIM]: at 12 m/s^2 the teacher loses most to sensing now: balance 86.5 % -> 95.3 % sensor off, 93.8 % latency off, 89.1 % spread off, 97.9 % all off; swing-up 88.3 % -> 99.2 % sensor off, 95.3 % spread off. Harder rigs: 'hard' rig worlds collapse teacher and L007 copies alike (balance ~20 %, swing-up 6-10 %); the weak 12-03 drive gives 60-67 % balance, 59-65 % swing-up (8 or 10 m/s^2 clamps do not rescue it). Robustness is limited by the controller design, not the copying. If the real cart still slips (open question 32), expect roughly the weak-drive numbers.
- Round 9 `0009_sensor_hard` queued: calibration vs radio loss, kf estimator / observer levels, parts off inside hard worlds.
- Round 9 `0009_sensor_hard` (teacher only, 12 m/s^2) [SIM]: RigObserver smoothing s = 8 is best (balance 88.5 %, swing-up 89.8 % holdout); s = 20 worse. The `kf` estimator is a dead end with these gains (4-8 %). Swing-up: no radio loss or no calibration error each give about +3 points (91.4 %), both 93.8 %. The calibration-off balance number is not reliable (calibration zeroed after reset causes a jump). Inside the 'hard' worlds, sensing (52.6 % with it off) and model spread (43 %) dominate.
- Round 10 `0010_videos`: rendered on the PC (cloud MuJoCo has no GL) with the record.py-style HUD, passing starts only: L007_env_swingup.mp4, L007b_accel_swingup.mp4, L007_env_balance.mp4 (project files TrainLoop/videos/, posted to Barney).
- Round 11 `0011_weakdrive` queued (train-queue 74f1f25): teacher search in the weak 12-03 drive (grid 11), copy lanes `L011` = L007 settings + `--rig-obs-s 8`, eval on 192/128 new starts, normal and weak drive.
- Round 11 `0011_weakdrive` (18 min) [SIM]: weak-drive teachers top out at 64.5 % balance (accel_cost 1, or speed-dependent clamp 0.6) vs 61.3 %, and 61.2 % swing-up with a 9 m/s^2 clamp vs 49.4 % at 12. Conclusion: the weak 12-03 drive cannot give the triple the authority it needs; that is a hardware fix (open question 32), not a training fix. L011 copies (L007 + observer s 8): balance env/accel 83.3/88.5 %, swing-up 91.4/87.5 %, weak drive 62/62 % and 60/45 %: within noise of L007 (+-2.5 points at 192 starts).
  - Seed overlap (6 copies L007/L007b/L011 x env/accel): balance 21 starts fail in all 6 (basin limit: failing starts are farther from upright, mean largest arm angle 0.040 vs 0.030 rad), swing-up only 3 of 26 fail in all 6 (copy-specific misses).
- Round 12 `0012_ensemble` queued (train-queue f59559a): two more L007-style copy lanes with new seeds and new DAgger starts (L012, L013; `imitate_rig_loop.py --episode-seed-offset`), then the mean action of 2/4/5 copies per lane (`loop_ensemble_eval.py`), weak drive, and median.
- Round 12 `0012_ensemble` (40 min) [SIM]: two more L007-style copy lanes with new seeds (L012, L013): balance 84.4-88.0 %, swing-up 85.2-89.1 % (seed spread of single copies: balance 83-89 %, swing-up 85-92 %). Ensembles (mean action of 2/4/5 copies, also median) do NOT help: balance 85.4-87.5 %, swing-up 87.5-89.8 %; weak drive 63 % / 66-68 %. The copies sit at the teacher's ceiling: all 23 balance starts that 8+ of 10 copies miss are teacher misses (26).
- Failure analysis of the 12 m/s^2 teacher (cloud, same starts) [SIM]: balance 22 of 26 misses fall within 0.65 s of the start (the start is outside what the clamped LQR can catch with 4-10 ms lag; not radio blocks or stalls), 4 run into the 0.36 m rail after 1-2 s. Once past the first second, 166/170 starts hold the full 10 s (97.6 %). No world parameter separates misses from passes (all effects < 0.5 sd; latency +0.46 sd). Swing-up: 6 of 14 misses catch and then run into the rail, 8 miss the catch. The plan (2026-12-03, weak-drive limits 9.5 N, 8 m/s^2) uses the full 0.26 m of track.
- Round 13 `0013_rail_margin` queued (train-queue bcf6c20): new swing-up plans made in the cloud with model/make_plan_rig.py --guess (healthy-drive limits 14 N / 18 N, envelope 12, accel 10): t26_h (0.26 m), t20_h (0.20 m), t20_h_e30 (0.20 m, catch speed 0.30 m/s), t16_h (0.16 m); teacher search on 384 new starts, plus balance cart weights. A 0.20 m plan with the weak-drive limits did not converge in 20 min.
- Round 13 `0013_rail_margin` (9 min, teacher only) [SIM]: **new swing-up plan = biggest swing-up gain since the 12 m/s^2 clamp.** On 384 new starts: plan t20_h_e30 (0.20 m track, healthy-drive limits 14 N / 18 N, envelope 12, accel 10, catch speed 0.30 m/s) with TV-LQR cart weight 0.05 m catches 95.1 %, t20_h 94.8 %, t26_h (same 0.26 m track, healthy limits) 93.8 %, the 2026-12-03 plan 87.5 %. With cart weight 0.07 the new plans give 91.1 %. Plans in project files TrainLoop/plans/ and train-queue jobs/0013_rail_margin/files/loop_plans/. Balance cart weights: cart_m 0.15 88.7 % vs 87.5 % (noise).
- Round 14 `0014_plan_copy` queued (train-queue dae2958): copy lanes L014 with plan t20_h_e30 (`loop_plan.py` switches the plan for teacher and policy inputs; model/triple_swingup_plan.json untouched), L014 vs L007 on the same 384 starts, weak drive, videos.
- Round 14 `0014_plan_copy` (20 min) [SIM]: copy lanes **L014** (L007 settings + `--plan-cart-m 0.05 --plan-file t20_h_e30`): swing-up env/accel 93.8/92.7 % vs L007 env/accel 89.1/87.8 % and L007b 86.7 % on the same 384 new starts; balance 86.5/86.5 % (192). **Weak 12-03 drive: L014 swing-up collapses to 11.7 %** (L007 ~60 %): the new plan needs the healthy drive. Videos L014_env_swingup.mp4, L014_accel_swingup.mp4 (project files TrainLoop/videos/). Command: `python lanes4_loop.py --imitate --prefix L014 --x-lp-obs 2 --lqr-accel-cost 1.5 --plan-cart-m 0.05 --teacher-clip 12 --env-a 12 --plan-file t20_h_e30` (train-queue jobs/0014_plan_copy/files).
- 2026-12-05 17:28 local: summary sent to Barney; asked whether the cart drive is fixed (open question 32) and what the loop does next. Round 15 (working on): plans that also survive the weak drive.
- 2026-12-05 17:31 local: **Barney paused the loop** (decision card). train-queue control.json `{"paused": true}` (c501312); no jobs after 0014, no check-ins. Round 15 (weak-drive-tolerant plans) not started; cloud plan t20_m_e30 (0.20 m, 11 N / 14 N, envelope 10, catch 0.30 m/s) was made, untested.
- Balance start-offset sweep (cloud, 12 m/s^2 teacher = BEST12, 128 starts per size, seeds 60000+) [SIM], answering Barney "is balance not possible / how much variance can 12 m/s^2 handle": test starts are each joint uniform +-0.03 rad (+-1.72 deg; top arm up to 5.2 deg), all speeds +-0.05 (rad/s, m/s), cart +-0.05 m; no push. Pass rate full rig / ideal (sensing, lag, slip, model error off; clamp on): +-0.29 deg 98.4/100 %, +-0.57 97.7/100, +-0.86 96.9/100, +-1.15 96.9/100, **+-1.72 (the test) 84.4/98.4**, +-2.29 69.5/87.5, +-3.44 38.3/53.9 %. So the 86.5 % balance number is the start spread at the edge of what 12 m/s^2 with 4-10 ms lag can catch; within ~+-1 deg per joint it is ~97 %. One start (seed 60001) fails at every size; turning off sensor noise, latency or model spread alone rescues it.
