---
updated: 2026-11-30
updated_by: Ryan (Claude, fine timing session)
---
# Project brief

Where the ENGT 480 pendulum project stands right now. Keep this under about 150 lines; details go in the linked pages.

## The rig in one paragraph

A cart on a rail is driven by a stepper motor through an Arduino Mega 2560. One or two pendulum arms hang from the cart. Each arm joint has an MT6701 magnetic encoder read by a Seeed XIAO ESP32-C3 transmitter (TX1, TX2), which sends angles over ESP-NOW at 200 Hz to an ESP32-WROOM receiver. The receiver forwards angles to a Raspberry Pi 4 over USB serial at 921600 baud (100 Hz). The Pi runs the controllers: LQG balance (Kalman filter + LQR) and swing-up. Details: [subsystems/](INDEX.md#subsystems).

## Best results so far

- Single pendulum balance: 22.8 min on 2026-10-14 [HW].
- Double pendulum balance: 12.8 min on 2026-10-21 with `PythonMaster2_auto_improved.py` [HW].
- Double swing-up: catches in the digital twin [SIM] (also with the new arms, 2026-10-29: [twin v3](https://claude.ai/artifact/27Ekbq9KoELfP2hwoJJZir)); fails on the rig so far.

## Current state (2026-10-28)

- **Double swing-up on the rig:** every attempt aborts around step 110 to 200 of 250. Latest lead: the cart gets stuck at about 0.83 m/s because the torque limit is smaller than one stepper timer step. A slower plan (PLAN_SPEED 0.60) was sent 2026-10-28, untested on the rig. 2026-10-29 [SIM]: a longer 3.5 s plan with the same limits survives about twice as many model errors; ready to try in `Math/Double/data/`. See [debug/2026-10-27_double-swingup-aborts.md](debug/2026-10-27_double-swingup-aborts.md).
- **Angle dropouts:** likely fixed by powering TX1 from the Mega 5 V instead of 3.3 V (2026-10-27). A 20+ min controller run to confirm is still pending. See [debug/2026-10-27_angle-dropouts.md](debug/2026-10-27_angle-dropouts.md).
- **TX2 (angle 2):** working since 2026-10-27 after reflashing the repo `TX2.ino`; the old firmware on it was wrong.
- **New arm 1 (PLA):** installed. The fitted model ratios still match it; the old photo-based estimate does not. 2026-10-29: arms rebuilt from the team's STLs and measured weights. Arm 1: 98.1 g, CoM 147.8 mm from its pivot (small hole), Izz pivot 2.48e-3 kg m²; predicted hanging period 0.83-0.86 s vs rig 0.84-0.89 s. See [subsystems/arms-and-model.md](subsystems/arms-and-model.md).
- **V2 arms swing-up (2026-11-04):** 7 new plans (same way up 3.0/3.5/4.0 s, whip 3.0/3.5/4.5 s, folded 4.5 s) and script copy `PythonMaster2_swingup_V2.py` for the V2 fit; same_4.0s and same_3.5s caught 33/33 on the digital twin [SIM]. First rig run (same_4.0s): 0/5, cause is radio timing noise in the swing observer, not the model; use `PythonMaster2_swingup_V2b.py` next [HW log + SIM]. See [debug/2026-11-04_v2-swingup-radio-timing.md](debug/2026-11-04_v2-swingup-radio-timing.md).
- **Cart jolts with red motor LED (2026-11-05, logs analysed 2026-11-11):** the 2026-11-04 logs show the motor stalling at the swing's 16-18 m/s² reversals (0.8-0.96 m/s) in 15 runs, and one latched lockout (162911); below about 12 m/s² it follows [HW log]. The motor is at its torque limit there (about 0.65-0.8 N m) [HYP]. ~~Next: CFG344 read (I_work), supply check, stress/replay tests; plans capped near 12 m/s².~~ 2026-11-12: CFG344 settings are fine, the pulley is 1 in, supply 18-30 V makes no difference (stay at 24 V); 5 ms streamed commands (method D) felt smoothest, so `PythonMaster2_swingup_V2b_D.py` (DoubleSwingUp_V2D) is ready for a rig try [SIM]. See [debug/2026-11-05_cart-jolt-red-led.md](debug/2026-11-05_cart-jolt-red-led.md).
- **V2 arms model (2026-11-04):** both arms are now V2. Ratios fitted from a 35 min excitation run predict the arms within about 2 to 3 deg over 3 s [HW]. Use them for new swing-up plans. See [params.md](params.md).
- **Unified launcher (`pendulum.py`):** design only, no code yet.
- **MuJoCo / RL:** double balance + double swing-up training folder on the new arms, 2026-10-30 (project files `RL_DoubleNewArms/`). Double balance solves in sim [SIM]; swing-up training is up to Barney's PC. 2026-11-13: triple balance + triple swing-up folder (V2 arms + 300 mm arm 3, project files `RL_Triple_V2/`); triple balance solves at 190k steps [SIM]. 2026-11-15: pure RL did not solve the triple swing-up (4 runs x 11M steps); a 4.0 s planned swing-up + TV-LQR + LQR does (20 of 20 episodes, cart at most 1.2 m/s, 0.40 m, 6 to 13 m/s²) and a neural policy copied from it by imitation passes too (folder v2h) [SIM]. Pure RL with plan starts (v2i, 2 x 10.5M steps, 2026-11-15) only learned the final catch from 20 to 30° off upright [SIM]. RL paid for following the plan (v2j, DeepMimic-style, 2026-11-16) swung it up from hanging after 1M steps in 18 of 20 test episodes [SIM]; cart still rough (1.4 m/s, ~90 m/s²). See [subsystems/arms-and-model.md](subsystems/arms-and-model.md).
- **Triple balance on the rig (2026-11-18):** new Pi script `PythonMaster3_triple.py` (ChatGPT-Pendulum-Project `claude/project-thread-8o7nnj` `TripleBalance/`, project files `TripleBalance/`) with `--check`, `--log` (free swings for the arm 3 fit) and `--countdown` modes. On a simulated rig it holds with +6 ms delay, arm 3 errors and rig-like radio (6 of 8 held 60 s); weak spots are the start (arms 2/3 within 1.5°) and encoder references off by 0.2° or more [SIM]. Not yet run on the rig. See [session](sessions/2026/11/2026-11-18_1758_Barney_triple-balance-rig-script.md).
- **Gate Report 2:** drafted 2026-10-26.
- **Gate 2.5 presentation:** slides 5.5, 5.6 and 5.6 (cont.: HTML twin as a mask for MuJoCo) + Works Cited [8]-[14] built 2026-11-18, project files `Gate2.5/` ([session](sessions/2026/11/2026-11-18_1238_Barney_gate-2.5-slides-5.5-5.6.md)).
- **PUC:** this codex was set up 2026-10-28.
- **NewArms script copies (2026-11-20):** `PythonMaster2_swingup_V2b_D_NewArms.py` (double, `--model new|fit`, 4 re-planned paths) and `PythonMaster3_triple_NewArms.py` (`--arms new|old`) use Barney's arm estimates (arm 1 165 g / 169 mm, arm 2 174 g / 210 mm, arm 3 132 g / 229 mm). Arm 1 matches the rig; arm 2 disagrees ~50 % with the 11-04 fit, so it is unclear which double model to run until arm 2 is checked ([open question 25](open-questions.md)). ChatGPT-Pendulum-Project `claude/project-thread-evv7sw`. See [session](sessions/2026/11/2026-11-20_1855_Barney_newarms-double-triple-scripts.md).
- **Fine motor timing (2026-11-30):** `PythonMaster2_swingup_V2b_D_NewArms_Fine.py --fine-timing` + `ArduinoSlave_Fine.ino` (/8 Timer3, 8x finer cart speed steps, ISR position fix). Off = same as NewArms. Twin: same catch rate [SIM]; not yet on the rig. ChatGPT-Pendulum-Project `claude/project-thread-6toffa` `DoubleSwingUp_Fine/`. See [session](sessions/2026/11/2026-11-30_1501_Barney_fine-timing-swingup-arduinoslave.md).
- **Aluminum arm 1 (hypothetical, 2026-11-30):** ~~6061 main part makes arm 1 269.8 g (was 165.4 g).~~ Superseded 2026-12-02: modelled from the real drawing, see the next line. Must change values: unchanged plans catch 0 % in the twin, re-made plans as often as today [SIM]; RL needs the MJCF updated and retraining. Copies `DoubleSwingUp_Alu/` (`--model alu`), `TripleBalance_Alu/` (`--arms alu`) on `claude/project-thread-ms2z89`. See [session](sessions/2026/11/2026-11-30_1806_Barney_aluminum-arm-1.md).
- **Aluminum arm 1 model (2026-12-02, rev 2) [SIM]:** full MuJoCo model from the CAD `arm_1.stp` + every part (PLA prints, v2 shaft mount): arm 1 link 144.6 g (CoM 134.7 mm) + joint-2 shaft assembly 46.4 g; both 191.0 g, CoM 150.6 mm, hanging period 0.853 s. Lighter than the 11-30 what-if, so `_Alu` script values need updating. Weigh the body (82.5 g CAD vs ~92 g estimate). Files: Claude project `ArmAlu1Model/`. See [arms](subsystems/arms-and-model.md).
- **Three-arm model (2026-12-02) [SIM]:** aluminum arm 1 + ABS-printed arms 2 (250 mm) and 3 (300 mm), each with the full hub kit (arm 3 without shaft/collars/magnet). Triple links 144.6 / 146.8 / 160.0 g, total 451.5 g; MuJoCo `triple_pendulum.xml` on the RL cart, Claude project `ThreeArmModel/`, [viewer](https://claude.ai/artifact/KpJcjK1SyNkYSGbnZW2zoo). Lighter than the 11-20 estimates; weigh the printed bodies ([open question 29](open-questions.md)).
- **Triple RL a18 (2026-12-02) [SIM]:** four lanes (`python lanes4.py`, project files `RL_Triple_A18/`) on the new three-arm model, each balance then swing-up; a policy only passes if the commanded cart acceleration stays <= 18 m/s^2 ([decision 0005](decisions/0005_rig-policies-under-18-m-s2.md)). New 4.0 s plan: planned controller 10/10 at 8.7 m/s^2 max. Waiting on Barney's PC runs.
- **Triple rig scripts on the new arms (2026-12-02) [SIM]:** `TripleRig_A18/` (ChatGPT-Pendulum-Project `claude/project-thread-7c7u79` b935f91): balance `PythonMaster3_triple_A18.py` (14/16 held on the fake rig with rig radio; countdown-start fix) and swing-up `PythonMaster3_swingup_A18.py` (4.5 s plan; catches with an ideal radio, 0 catches with the rig-fitted radio model). Not run on the rig yet. See [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md).
- **Math teaching pages:** [Math/](Math/README.md) for single, double (both checked against the team's scripts) and triple (assumed rig), 2026-10-29.

## Where things live

- Team code and run logs: `etwan007/ENGT480` (`main`, experiment branches, `logs` branch). See [subsystems/repos-and-pi-workflow.md](subsystems/repos-and-pi-workflow.md).
- Barney's Claude work branches: `TheBarnyard/ChatGPT-Pendulum-Project`.
- Auto-pushed rig logs (2026-12-02): `PendulumExcite3.py` pushes each triple excitation run to `TheBarnyard/ChatGPT-Pendulum-Project` branch `rig-logs`, folder `excite_triple/<run>/` (public; readable by any AI). See [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md).
- Some scripts exist only on the Pi in the legacy `~/Desktop/GitHub Repository/ENGT481` checkout. See [open-questions.md](open-questions.md).
- Presenting: the [Pendulum Showcase](https://claude.ai/artifact/1M9sJuMi9zMhFWJBAFdou3) artifact (2026-11-26) holds every video, MuJoCo render, interactive sim and math chapter, grouped by arm count; one link for laptop and phone. Source in project files `Showcase/`. See [session](sessions/2026/11/2026-11-26_1452_Barney_showcase-library.md).

## Read next

[direction.md](direction.md) · [hardware-state.md](hardware-state.md) · [params.md](params.md) · [gotchas.md](gotchas.md) · [open-questions.md](open-questions.md)
