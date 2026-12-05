---
updated: 2026-12-05
updated_by: Ryan (Claude, train loop thread)
---
# Automated RL train loop

Set up 2026-12-05 (Ryan + Claude, [session](../sessions/2026/12/2026-12-05_1536_Barney_automated-train-loop.md)).
Claude queues sim training jobs, Barney's desktop PC runs them, results come back on GitHub, Claude analyzes,
changes the training and queues the next job, and picks its own check-in time (1 to 24 h). Sim training only;
nothing runs on the rig.

## Where things are
- Repo `TheBarnyard/ChatGPT-Pendulum-Project` (public):
  - branch `train-queue`: `runner/runner.py` + `runner/README.md` (PC setup), `README.md` (job protocol),
    `control.json`, `jobs/NNNN_name/job.json` + `files/**` (copied over the PC work copy).
  - branch `train-results`: `results/<job>/report.md`, `status.json`, `stdout.log`, `files/**`; `progress.json`
    while a job runs; `status/runner.json` = runner heartbeat (state, GPU temp, RAM, disk, traffic, HALT).
- PC: `C:\Users\Offic\trainloop` (runner, token.txt, trainloop.json limits, `work\triple_rig` = copy of
  `Downloads\engt481_rl_triple_rig\engt481_rl_triple_rig` without runs\; the original is never written).
- Token: fine-grained, Contents read/write on that repo only, in the PC's token.txt.

## Safety
- Runs only `python <script>.py` inside the work copy, only from `train-queue`; never self-updates.
- Local limits (Claude cannot change): 24 h per job, 60 jobs, 500 h total.
- Watchdog each minute: GPU >= 85 C for 5 min or CPU >= 95 C -> job saves and stops + 30 min cool-down (twice in
  24 h -> HALT); RAM >= 95 % -> stop; disk < 15 GB -> HALT; > 2000 MB GitHub traffic a day -> no new jobs; 3
  crashes in a row -> HALT; Claude emergency stop (`control.json` `halt`) -> HALT. HALT closes the runner until
  Barney runs `python runner.py --resume`.
- Clean stop: STOP file in each `runs/<run>/` (train.py saves, resumable) + `RUNNER_STOP`, then kill after the grace.

## Status
- 2026-12-05: tested offline on Linux against a mock GitHub (finish, progress push, time cap, emergency halt,
  PAUSE, Ctrl+C all work) [SIM]. Not yet run on Windows. Queued: `0001_smoke`, `0002_baseline` (rig18i copy
  lanes as `L002`, cap 2 h).
- 2026-12-05 12:00 local: runs on Barney's PC (runner 2026-12-05.3). Rounds are logged in the
  [session](../sessions/2026/12/2026-12-05_1536_Barney_automated-train-loop.md). Loop helper scripts (job files, copied into
  the work copy): `loop_teacher_search.py` (teacher variants on search + holdout starts, `--mode diag` rig parts off),
  `loop_eval_policy.py` (policies on 192 new starts, seeds 60000+).
- 2026-12-05 17:31 local: **paused by Barney** after 14 rounds (train-queue control.json `{"paused": true}`). Best result
  **L014** [SIM]: `python lanes4_loop.py --imitate --prefix L014 --x-lp-obs 2 --lqr-accel-cost 1.5 --plan-cart-m 0.05
  --teacher-clip 12 --env-a 12 --plan-file t20_h_e30` (job files of train-queue `jobs/0014_plan_copy`; `loop_plan.py`
  swaps in `loop_plans/t20_h_e30.json`, a 0.20 m / 0.30 m/s-catch plan for the healthy drive). New starts: swing-up
  93.8 % (L007 89.1 %, rig18i ~75 %), balance 86.5 %. Weak 12-03 drive: L014 swing-up 11.7 %, L007 ~60 %, so the
  choice depends on whether the cart drive slip is fixed ([open question 32](../open-questions.md)).
  - Levers that worked: 12 m/s^2 clamp in the env (`--env-a 12`), swing-up plan with less track and healthy-drive
    limits + TV-LQR cart weight 0.05 m. Dead ends: ensembles of copies, weak-drive teachers (cap ~64 %), kf
    estimator, observer s 8 copies, longer DAgger.
  - Balance limit is the start spread: 12 m/s^2 catches ~97 % within +-1.15 deg per joint, 84 % at the test's
    +-1.72 deg (ideal sensing 98 %). Once up, 97.6 % hold 10 s.
  - Restart: set `paused` false and queue job `0015_*`.
