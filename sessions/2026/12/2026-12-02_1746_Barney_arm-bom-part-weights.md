---
type: session
date: 2026-12-02
time: 17:46 (UTC)
member: Barney
ai: Claude project thread
topics: [arms-and-model]
status: wip
pages_applied: yes
transcript: none
---
# Arm 1 BOM purchased-part weights

## Goal
Grams per unit and qty x unit for each purchased part on the arm BOM (set screws ignored), for the arm 1 mass model (6061 arm body ~92 g estimated separately).

## Findings
| Qty | Part | g each | g total | Source |
| --- | --- | --- | --- | --- |
| 1 | MT6701 module (AOICRIE) | ~1.0 | 1.0 | [?] computed (PCB ~15x15x1.6 mm FR4 + parts, no header); no listing gives a weight |
| 1 | Shaft McMaster 1272T38 (8 mm steel, 1 ft stock) cut 50 mm | 19.6 | 19.6 | [HW] scaled from Barney's 100 mm = 39.2 g (2026-10-29); steel calc 19.7 g |
| 2 | Collar McMaster 6058N16 (303 SS set-screw collar, DIN 705, 8 mm bore, 16 OD, 8 W, per Barney) | 9.2 | 18.3 | [?] computed: ring 1206 mm3 minus M5 tapped hole ~55 mm3, at 8.0 g/cm3; excludes its set screw |
| 2 | 608 bearing McMaster 5972K91 | 11.8 | 23.6 | [HW] Barney 2026-10-29; SKF 608-2Z catalog 12 g |
| 6 | SHCS M3x16 18-8 (91292A115) | 1.17 | 7.0 | ISO 4762 table 1.16 kg/1000 at 7.85 (fasten.it), scaled to 7.93 g/cm3 |
| 4 | SHCS M3x8 18-8 (91292A112) | 0.81 | 3.2 | same table, 0.80 kg/1000 |
| 4 | M2x8 PT thread-forming pan head 18-8 (99461A916) | ~0.22 | 0.9 | [?] computed; fastenersuperstore carton 2.19 lb / 3000 pcs gives <=0.33 g upper bound |
| 1 | XIAO ESP32-C3 (DigiKey 102010572) | 4 | 4 | Digitec spec "4 g" (coverage unstated). Conflicts a bit with Barney's ESP32 mount + XIAO = 4.8 g (would leave 0.8 g for the mount) |
| 1 | BetaFPV BT2.0 300 mAh 1S 30C | 8.28 | 8.28 | betafpv.com "8.28g(1pcs)" (getfpv's older PH2.0 version says 7.5 g) |
| 1 | Radial Magnets 8995 N35 6x2.5 mm diametric | 0.53 | 0.53 | radialmagnet.com 0.0187 oz; calc 0.530 g at 7.5 g/cm3 |
| 1 | BT2.0 female connector | 0.24 | 0.24 | betafpv.com "Female Connector - 0.24g/PCS" (male 0.34 g) |

Subtotal without collars 68.4 g; with the computed collars 86.7 g (set screws excluded).

## Dead ends
- McMaster product pages (and category pages) return no product text to Claude's fetcher, so no McMaster-listed weights; 1272T38 identified via a UT Austin materials list ("8-mm diameter steel shafts, 1-ft long").

## Open questions and next steps
- MT6701 board, XIAO and M2 screws: weigh if a 0.01 g scale is available.

## Follow-up (2026-12-02 12:57 local): Barney's compiled arm 1 table
- Barney's sheet (columns: Vector's weighing, website, Google AI, Claude, PLA, ABS) adds: 6061-T6511 arm body ~92 g; printed parts new versions PLA/ABS: shaft mount 5.0/4.2 g, sensor mount 3.6/3.0 g, ESP32 mount 2.9/2.4 g, battery mount 8.0/6.7 g (Vector's 7.1 / 5.2 / 4.8-with-ESP g may be the old bulky versions). Google AI figures were close to Claude's (collar ~8.5, MT6701 ~2.1).
- Arm 1 total (aluminum body + purchased parts 86.8 g, set screws excluded): about 198 g with PLA mounts, 195 g with ABS [?, mostly listed/computed].
- If the 4.8 g "ESP32 mount with ESP" was the same mount as the 2.9 g PLA one, the bare XIAO is ~1.9 g, not the listed 4 g (would drop the total ~2 g) [HYP].

## Follow-up (2026-12-02 13:30 local): aluminum arm 1 3D model for MuJoCo
Barney asked for a detailed MuJoCo model of arm 1 with the 6061 body and every part (prints black, screws, velcro strap: under the mount, through its mouth, around the arm, velcros on itself). Inputs: drawing `arm_1.pdf`, team STLs (sensor, ESP32, battery mounts), assembly manual, 12 photos (old battery mount in photos; new battery and mount win). Shaft mount has no STL: modelled from the manual photos and Barney's description (hollowed like the sensor mount, seat height = one 608), mass set to his table (5.0 g PLA / 4.2 g ABS).
- Files: Claude project folder `ArmAlu1Model/` (build_arm1_alu.py, inputs/, out/: `arm1_alu_single.xml`, `arm1_alu_body_snippet.xml`, meshes, per-part STLs, GLB, mass_properties.json, README). Viewer: https://claude.ai/artifact/AywA6Q9AwzNKMnrdpQRsLC
- Results [SIM]: arm 1 link 146.40 g, CoM 134.94 mm from the pivot, I_com 7.2143e-4, I_pivot 3.3870e-3 kg m^2, period 0.831 s. Joint-2 shaft assembly (shaft, 2 collars + set screws, magnet, 2 bearing inner rings; turns with arm 2) 46.37 g at 200 mm. Both rigid 192.76 g, CoM 150.59 mm, I_pivot 5.2429e-3, period 0.853 s (MuJoCo sim 0.8527 s).
- Arm body from the drawing (truss pockets, Ø22 x 7 bearing pocket open on the sensor face, 1 mm floor) at 2.70 g/cm^3 = 82.3 g, vs ~92 g in Barney's table [?]. Prints at 1.24 g/cm^3 (fits Vector's weighings of the old mounts): sensor 3.75, ESP32 2.98, battery mount 8.26 g. XIAO bare = 4.8 - 2.98 = 1.82 g (so the listed 4 g is with something else).
- Stack-up (Z, mm, + = shaft-mount/arm-2 side): arm -4..4, bearing A -4..3, shaft mount 4..12.5, bearing B 4..11, collar A 11..19, collar B -12..-4, shaft -12..38, sensor mount -4..-14, MT6701 board -14..-15.6, battery 9..15.1.
- Assumptions: magnet in a Ø6 x 2.5 shaft-end pocket; collar set screws M5 x 5, cart clamp 2 x M4 x 12; MT6701 board 23 x 23 mm; velcro, wires, zip ties estimated (<2.5 g total); arm 2 clamp site at Z 28.5 mm.
- The 2026-11-30 aluminum what-if (269.8 g, printed STL shape at 2.70) is superseded for masses: the real body is the drawing's truss, 82.3 g not 138.9 g. `DoubleSwingUp_Alu` / `TripleBalance_Alu` values not yet updated.
- Next: weigh the body; time 10 hanging swings (arm 2 off, model 8.53 s); then update the _Alu script values and RL MJCF with this model.

## Follow-up (2026-12-02 13:50 local): aluminum arm 1 model rev 2
- Barney sent the Inventor CAD `arm_1.stp` (author neko, 2026-10-25; material Aluminum 6061, 2.70): 30 553 mm^3 = **82.49 g**, CoM 107.8 mm from the pivot. Matches the drawing-based body within 0.5 % of volume (162 / 109 mm^3 differences) and the same orientation (bearing pocket Ø22 x 7 open on the sensor face, 1 mm floor with Ø20; M4 tap drill Ø3.24 across the tip; tapped holes Ø2.46). The model now uses the CAD mesh.
- Barney sent `arm_shaft_holder-v2.stl` (the real shaft mount): 35.1 x 30 x 8 mm, Ø22 seat 7 mm + 1 mm Ø20 lip, 4 x Ø3.4 on Ø32; 3473 mm^3 solid = **4.31 g** at 1.24 g/cm^3 (replaces the modelled one and the 5.0 g table value). Shaft mount top Z 12 (was 12.5).
- Barney: all mounts were printed in PLA [HW confirmed]. Velcro is much thinner than modelled, and a second velcro tie holds the encoder wires between the encoder (sensor) mount and the ESP32 mount. Modelled both as 1/4 in thin ties, 0.8 mm, 0.045 g/cm^2 [?]: only 6 mm between the ESP32 mount (ends X 174) and the sensor mount (starts X 180), and the battery mount's under-channel (X 126.5..145.3, ~1.2 mm tall) has 11.5 mm before the ESP32 mount, so a 1/2 in tie fits neither. Removed my assumed micro zip tie on the encoder wires.
- Rev 2 results [SIM]: arm 1 link **144.61 g**, CoM 134.72 mm, I_com 7.1921e-4, I_pivot 3.3440e-3 kg m^2; joint-2 shaft assembly 46.37 g; both rigid **190.98 g**, CoM 150.57 mm, I_pivot 5.1999e-3, period 0.853 s (MuJoCo 0.8532 s). Files and viewer updated (viewer version 2).

## Follow-up (2026-12-02 14:10 local): printed arms 2 and 3, three-arm model
Barney: arm bodies 2 and 3 are still 3D printed, ABS, 20 % infill, 4 walls (`arm_2_3dp.stl` 250 mm, `arm_3_3dp.stl` 300 mm). Every part on arm 1 is also on arms 2 and 3. Arm 3 has NO shaft, magnet or collars, but keeps 2 x 608, battery, XIAO, MT6701, all PLA mounts, the shaft mount and all screws.
- Printed body mass: `print_mass.py` slices the STL like a slicer (printed flat, 0.2 mm layers, 4 x 0.42 mm walls round every outline and hole, 4 top + 4 bottom layers, 20 % sparse, ABS 1.04 g/cm^3). Same model gives 31.55 g for the printed PLA arm 1 that weighed 34.5 g (2026-10-29), so x 1.094. **Arm 2 body 34.84 g** (solid 65.98 g), **arm 3 body 40.74 g** (solid 78.46 g) [SIM, calibrated]. CoM/inertia use the as-printed density split.
- Assumed: the Ø4.7 holes in the printed arms hold brass M3 heat-set inserts (10 per arm, 0.35 g each) [?]; tip hole keeps arm 1's 2 x M4 x 12 set screws [?].
- Arm alone (everything that turns with it, CoM from its own pivot) [SIM]: arm 1 144.61 g / 134.72 mm / I_pivot 3.344e-3; **arm 2 100.47 g / 188.86 mm**, I_com 5.830e-4, I_pivot 4.166e-3 kg m^2 (+ joint-3 shaft parts 46.37 g at 250 mm, which turn with arm 3); **arm 3 113.67 g / 230.10 mm**, I_com 9.521e-4, I_pivot 6.971e-3.
- Links as they move in the triple: 1 = arm 1 144.61 g / 134.72 mm; 2 = arm 2 + joint-2 shaft assembly 146.83 g / 129.22 mm, I_com 1.716e-3; 3 = arm 3 + joint-3 shaft assembly 160.04 g / 163.43 mm, I_com 2.697e-3. Total 451.5 g.
- Hook-up: each arm's small hole clamps the shaft through the bearings of the arm below, on the shaft-mount (+Z) side. Arm spacing 34 mm along the hinge = upper arm's outer face flush with the 50 mm shaft end. Clearance at any joint angle 13.0 mm (upper arm over the lower arm's battery mount). At 24 mm spacing (arm down on collar A) the shaft sticks 10 mm out of arm 2 and hits arm 3's XIAO zip tie / ESP32 mount (-2.9 mm). Cart shaft not modelled.
- Files: Claude project folder `ThreeArmModel/` (`build_arm.py --arm 1|2|3`, `print_mass.py`, `assemble_triple.py`, `out/arm1..3/` single-arm MJCF + meshes + per-part STLs + GLB + mass_properties.json, `out/triple/triple_pendulum.xml` on the RL v2j cart with its joint names, damping, actuator and sensors; README). Viewer (posable triple on the cart, per-link CoM, parts tables): https://claude.ai/artifact/KpJcjK1SyNkYSGbnZW2zoo. Arm 1 viewer figures fixed (were rev 1 numbers): https://claude.ai/artifact/AywA6Q9AwzNKMnrdpQRsLC
- Conflict with Barney's 2026-11-20 estimates (arm 2 with shaft 174.0 g / 209.5 mm; arm 3 132.5 g / 228.8 mm): this model gives arm 2 + joint-3 shaft parts rigid 146.83 g / 208.17 mm and arm 3 113.67 g / 230.10 mm. Lighter mainly from the measured-style 34.8 g printed body vs 43 g bar and the 50 mm shaft (19.6 g) vs 100 mm (39.2 g). Added to open-questions #29.
- Next: weigh the printed arm 2 and 3 bodies; confirm inserts and the arm spacing on the shaft; then put the triple MJCF into the RL folder and the triple scripts.

## Follow-up (2026-12-02 15:00 local): four triple RL lanes, cart acceleration under 18 m/s^2
Barney: run 4 separate triple balance trainings at once, all slightly different, then 4 swing-up trainings; to be used on the rig a policy must never exceed 18 m/s^2 cart acceleration (penalty or incentive, any method), so passing requires staying under 18. Use the new three-arm masses (coordinator).
- Folder `engt481_rl_triple_a18` (from v2j): Claude project folder `RL_Triple_A18/` (zip sha256 b529cea8...), `TheBarnyard/ChatGPT-Pendulum-Project` branch `claude/project-thread-7c7u79` `RL_Triple_A18/` (commit 87a97c5). Model = the three-arm model above (meshes decimated); old V2-arms model kept as `*_v2arms_old`.
- New swing-up plan for these arms (`model/make_plan.py --accel 10`): 4.0 s, 0.40 m, 1.2 m/s, peak 6.4 m/s^2. Planned controller (`plan_expert.py`): 10/10 pass, score 946, commanded accel max 8.7 m/s^2, same with the 18 cap [SIM].
- `python lanes4.py`: lanes `cap` (speed command ramps at most 18 m/s^2), `accel` (policy commands acceleration, max +-18), `penalty` (reward lost above 12 m/s^2, a step over 18 earns 0, floored at 0), `gentle` (reward x 1/(1+e^2): 1 below 6, 0.5 at 18). Each lane: triple_balance (with the plan inputs, `--plan-obs`) until 3 passes or 2M steps, then triple_swingup (v2j track reward + hold bonus, 60 % plan starts) warm-started from its own balance; lanes never stop each other. Pass test (`train.py --accel-pass 18`) on the COMMANDED acceleration (speed-command change per 10 ms). `--resume`; dashboards `python dashboard.py --port 8000..8003 --lane cap|accel|penalty|gentle`; `python report.py --prefix a18`.
- Dead end: a subtractive penalty that could make a step negative taught the penalty lane to fall at once (eval return 9.8, 0 % upright at 50k steps); flooring the step reward at 0 fixed it (124.8 at 40k) [SIM].
- Cloud CPU test (4 lanes, cpu,8,4,512): handoff balance -> swing-up, pause and resume work; accel lane first balance pass at 87k steps (100 % upright, 17.6 m/s^2). Full results pending.
- Rig: a `cap` policy needs the Pi to clamp the speed step to 0.18 m/s per 10 ms; an `accel` policy needs the Pi to integrate its output into the speed command.

## Follow-up (2026-12-02 15:30 local): Pi code for triple balance and triple swing-up on the new arms
Barney (15:05): with the new arms, give Pi code (with the updated Arduino sketch and methods) to download and run a triple balance and then a triple swing-up, by 16:30; accuracy first. RL lanes will not finish in time.
- Folder `TripleRig_A18/`: ChatGPT-Pendulum-Project branch `claude/project-thread-7c7u79` commit b935f91 (pinned install tested), Claude project files `TripleRig_A18/`. Pi folder `~/Desktop/TripleRigA18`.
- `PythonMaster3_triple_A18.py` = copy of `TripleBalance_Alu/PythonMaster3_triple_Alu.py` with `--arms a18` (default; links 144.6/146.8/160.0 g, CoM 134.7/129.2/163.4 mm, I_com 7.19e-4/1.716e-3/2.697e-3) and a countdown fix: the old countdown ran the falling model (Phi) on the hand-held arms, so at GO the filter had a false arm speed and the cart kicked at the full 15 m/s^2; the held arms now keep zero speed. [SIM] old countdown 0/2 held with a clean radio, for the Alu script too; fixed 1/1 clean.
- Balance [SIM] (fake rig, rig-fitted radio, manual start): 14/16 held 40 s (radio 4/4, mass/inertia +/-15 % 4/4, CoM +10 mm 2/2, let go 0.1 s late 2/2, stall-check 1/1); fails with encoder zero errors 1/0.5/-0.5 deg (0/2). Countdown start 7/16: prefer two people (one holds, one presses Enter).
- `PythonMaster3_swingup_A18.py` (new): the team swing-up method (PythonMaster2_swingup/V2b) for 3 arms, using the balance script's receiver/Arduino helpers. Plan `triple_swingup_A18_4.5s.json` (nlink_cart.plan_team_homotopy at the double plans' limits: 4.5 s, +/-0.25 m, 0.75 m/s, peak 6.1 m/s^2, motor top 1.0 m/s) + swing_sim.build gains (TV-LQR, balance LQR) precomputed; nonlinear observer with a V2b-style per-arm KF (less trust when fast, stale skip, age correction); `--fine-timing` (ArduinoSlave_Fine probe); every command checked AFTER timer rounding to <= 17.5 m/s^2 per 10 ms; one attempt per run, abort 35 deg / 0.36 m, brake 8 m/s^2.
- Swing-up [SIM]: ideal radio catches and balances (peak commanded 10.5 m/s^2; 16.0 with 2-count noise); team sim swing_sim: exact, noise, mass +/-5 %, friction x3 caught, inertia +10 % not. **Rig-fitted radio model: 0 catches in ~45 runs** (seeds, mass +/-5 %, inertia +/-10 %, CoM +/-5 mm, fine timing, observer timing-noise 2/5 ms, latency offset 0/3/5 ms, disturbance 3/10, tracking weights 3 deg / 60 deg/s / accel 8, abort 60 deg, innovation gating, a 5.0 s plan): all abort at 3.1-4.2 s, ~35 deg off the plan, cart saturating at 16-17.5 m/s^2. 10 % lost sends alone, or blockages alone, already break it; a loss-free link (~2 ms) catches. Estimate error 5-8 deg at fast moments from readings delayed in the TX retry queue (see gotcha 2026-11-04); the triple plan has no margin to recover late in the swing. Dead ends: all the variants above.
- Arduino: `ArduinoSlave_Fine/ArduinoSlave_Fine.ino` (2026-11-30 copy), flash with `$HOME/bin/arduino-cli compile/upload -b arduino:avr:mega -p /dev/ttyACM0`; optional if the Mega already has it.
- Not run on the rig yet. Next: rig balance runs (CSV), then a swing-up try; for a real chance the radio needs the reading's true sample age or a newest-only (no FIFO retry queue) transmitter.

## Follow-up (2026-12-02 16:39 local): TX1 board replaced
Barney: the team replaced TX1's ESP (XIAO ESP32-C3, arm 1 pivot encoder); asked for Pi commands to reflash TX1.
- Gave: copy the Pi's legacy `~/Desktop/GitHub Repository/ENGT481/Code/Wireless/Transmitters/TX1/TX1.ino` (unedited) to `~/TX1Flash/TX1/`, check sha256 f12f4246dff58bc0... (= `TX1.ino` in Barney's 2026-11-20 firmware zip: SENDER_ID 0, channel 6, master MAC FC:B4:67:F6:50:F4, 200 Hz), compile + upload with `$HOME/bin/arduino-cli`, FQBN `esp32:esp32:XIAO_ESP32C3:CDCOnBoot=cdc`, port `/dev/serial/by-id/usb-Espressif*` (only that XIAO on USB). Then `PythonMaster3_triple_A18.py --check` and wiggle arm 1 (slot 1).
- Receivermaster (framed v1) accepts packets by `sender_id` from any MAC, so no receiver change [code read, 11-20 zip]. New TX1 MAC B0:A6:04:00:E2:54 (USB serial id) [HW]. First upload: compile OK, upload failed "port busy" (Errno 16): process `sensor-server` held /dev/ttyACM1; after `kill` the upload succeeded (esptool 5.3.1, hashes verified, 2026-12-02 16:47 local) [HW]. Next: --check, wiggle arm 1 -> slot 1.

## Follow-up (2026-12-02 17:13 local): first triple swing-up rig run, angle 3 dropout
- Rig run `swingup_triple_20261202_171127_761787.csv` (Pi `~/Desktop/TripleRigA18/run_logs/`, `--fine-timing`, probe TMR8 OK, slots [1,3,2]): tracked the plan for 0.5 s [HW] (t=0.52 s cart -245 mm vs plan -228, arms 179.8/169.2/154.6 vs plan 177.5/170.3/151.4 deg), then stopped at cycle 68 (0.68 s): "angle 3 without a fresh reading for 9 frames"; braked from +0.60 m/s. Barney: it keeps stopping on angle 3. At rest (`--check`) ages 1-8 ms, a few 12-14 ms; calibration skipped 2-3 frames.
- Barney asked for a 30-frame limit: swing gap limit now 30 (`--max-gap`), balance phase stays 8 (triple falls in << 0.3 s); stop message shows slot status/age; new `gap_report.py` (status counts, ages, longest unusable run, last 25 cycles). Commit 260d1c7 (install tested).
- Cause unknown [?]: encoder_read_failed (joint-3 magnet/wires under motion), wireless timeout, or TX reboot (battery connector) on the arm-3 transmitter. Slot mapping [1,3,2] not re-verified since TX2/TX3 changes; asked Barney for gap_report output and a `--check` bend-arm-3 test.

## Follow-up (2026-12-02 17:23 local): triple excitation logger that pushes its logs to GitHub
Barney: a program for exciting the pendulum, 3 arms, auto logging and auto pushing the logs to a GitHub Claude can read.
- `PendulumExcite3/PendulumExcite3.py` = copy of `PendulumExcite/PendulumExcite.py` (2026-10-27, unchanged): ChatGPT-Pendulum-Project branch `claude/project-thread-7c7u79` commit f1c7e68 (pinned install tested), Claude project files `PendulumExcite3/`. Suggested Pi folder `~/Desktop/PendulumExcite3`.
- Triple changes: arms on receiver slots 1,3,2 (`--arms` to change); first resonance guess 0.68 Hz (a18 hanging modes 0.68/1.42/2.51 Hz [SIM]); adaptive excitation gain for the oscillating motions (start 0.4, x0.75 per swing hold, x1.1 after a motion under 45 deg, 0.2-1.0); swing hold (any arm > 90 deg) brakes at 1.5 m/s^2 instead of 5.4 and resumes after 3 s with every arm inside 60 deg. Limits unchanged (+/-0.15 m plan, 0.6 m/s, 6 m/s^2).
- Dead end [SIM]: with the original settings, chirps near the 1.4/2.5 Hz modes tripped the 90 deg hold repeatedly, the hard governor stop flung arm 3 to 160-180 deg, and holds took up to 51 % of a run.
- Push: after each run (and `--push-pending` for missed runs) the run folder goes to `TheBarnyard/ChatGPT-Pendulum-Project`, branch `rig-logs` (logs only, created by the first push), folder `excite_triple/<run>/`, one commit per run, via the GitHub git-data REST API (urllib, no git needed). Files > 1 MB gzipped, > 10 MB split into .partNN. Token: fine-grained, only that repo, Contents read/write, stored on the Pi at `~/.config/pendulum_push_token` (chmod 600), never printed. `--push-test` checks it. The repo is public, so the logs are public.
- [SIM] fake rig with rig-fitted radio, 4 x 5 min: all clean, peak commanded 5.9 m/s^2, travel <= 0.13 m, 1-2 holds per run (10-41 % of time: the triple rings long at the fitted pivot damping); after a hold triggers, arm 3 can still reach 140-160 deg as energy moves between the arms. Push: mock GitHub API test all pass (create branch, add run, concurrent push 422 redone, bad token, parts, skip unfinished); real GitHub reads OK; writes untested from the cloud (proxy blocks API writes), first real write = Barney's `--push-test`.
- Not run on the rig yet. Its per-slot status/age columns also help the angle-3 dropout question (#30 follow-up).
- 17:49 local: Barney's `--push-test` from the Pi worked [HW]: branch `rig-logs` created (commit 3f711ca), `excite_triple/push_test.txt` readable from a Claude session.

## Follow-up (2026-12-02 17:56 local): high-energy excitation PendulumExcite3_hot.py
Barney: another excite with much more exaggerated movements (errors grow with speed, chaos, rattle from arm bending); stay inside the safe track and keep the limit switches working; more and more energy.
- `PendulumExcite3/PendulumExcite3_hot.py` (copy, PendulumExcite3.py unchanged), commit 46378ca (pinned install tested), same Pi folder/token/push; logs `run_logs/hot_<stamp>/` -> rig-logs `excite_triple_hot/`.
- Limits 1.0 m/s, 12 m/s^2 (motor follows to ~12, stalls at 16-18 [HW 2026-11-11]); SENT speed (after timer rounding: one timer step is ~0.08 m/s near 1 m/s) limited to 15 m/s^2 per 10 ms; plan +/-0.25 m, soft 0.30, abort 0.36 m (track ~+/-0.54 m switch to switch). Energy level 0.35 -> 1.0 over 10 min scales every motion's speed/accel (`--start-level`, `--ramp-s`, `--accel`, `--speed`).
- New motions: pump (closed-loop a = sign*A*sgn(w1 cos th1) inside +/-X, sign learned from arm-1 energy growth; sign +1 worked in sim), shake (2.5-8 Hz square at full accel), bang (random full-range moves, reversals at speed).
- Hold: arms' energy (a18 model, cart still) capped at 1.4 x level x E_UP (E_UP = all upright 3.26 J); resume under 80 % of cap and arms < 1500 deg/s for 1 s; any arm > 3000 deg/s holds too. Dead end [SIM]: a spin-only hold (1500/600 deg/s) held 83 % of the time (triple chaos keeps arm 3 at 300-4000 deg/s).
- [SIM] 2 x 12 min rig radio: clean, sent accel <= 13.9 m/s^2, cart <= 0.26 m, holds 39-47 % of time; pump at full level puts the arms over the top in 1-3 s. Not run on the rig yet.

## Follow-up (2026-12-02 18:28 local): first hot run, model vs real motion
Barney ran several hot excites (only `hot_20261202_181835` reached rig-logs; 401 s, radio clean 40058/40062 frames valid, ages p50 3 ms). It ended on a limit switch while the step count said -149 mm: ~0.34 m of lost steps from motor "dragging" at a bang segment, 0.74 m/s and 8.9 m/s^2 [HW]. Use `--accel 8`. The energy hold triggered 42 times.
- Asked: how far off was today's triple swing-up model from the real motion. `ModelCheck_A18/` (ChatGPT-Pendulum-Project branch claude/project-thread-7c7u79 commit cb38791; project files `ModelCheck_A18/`): replay of the a18 model from the measured state, driven by the sent cart speeds (784 windows). Swings < 90 deg, median error arm 1/2/3: 0.25 s 4/4/5 deg, 0.5 s 6/9/9 deg (motion 16-27 deg), 1 s 5/11/10 deg; > 90 deg 20-40 deg (about the size of the motion). Slowest mode 0.688 Hz measured vs 0.680 model.
- Dead ends: cart sign flip, +20/50 ms cart delay, stepper lag 50 ms, viscous friction x10-x1000 (joint 1 or all), Coulomb 5-20 mN m, arm 1 mass x1.5, inertia x2 did not reduce the error.
- Ratio fit (P, J2r, J3r, B over J1; 140 windows, starts free; 16 rounds): scales P1 0.83, P2 0.58, P3 0.60, J2r 0.53, J3r 0.37 (bound), B joint 1 ~0, joint 2 x3.7, joint 3 x166; modes 0.72/1.46/3.74 Hz. Held-out error 0.5 s ahead 4.5/10.2/6.2 -> 3.6/7.2/6.8 deg: arms 1-2 better, arm 3 not. Not physical values [HYP]: something at joint 3 (play/rubbing/flex) or the unweighed printed arms. Open question 31.
- Consistent with the swing-up run tracking the plan within 2-4 deg for 0.5 s; the 4.5 s plan needs the model to hold much longer.

## Follow-up (2026-12-03 15:12 local): AngleSensorDiagnostic in the excite folder, accel-only excite
- `AngleSensorDiagnostic.py` (+ angle_protocol helpers) added to the PendulumExcite3 install (commit 8a8e560).
- Barney: another hot triple excite with no max energy or velocity, only a max acceleration ("that will naturally choke off the energy"). `PendulumExcite3/PendulumExcite3_accel.py` (copy of _hot), commit 1f2deb3 (pinned install tested): no energy/spin hold, no ramp, no cart speed cap in the motions; accel 8 m/s^2 default (`--accel` <= 12), sent speed change <= 1.25 x accel per 10 ms after timer rounding; detects ArduinoSlave_Fine by the TMR8 probe and uses the /8 timer (speed ceiling 3.0 m/s), else 1.2 m/s (coarse timer step > accel limit above that). Track 0.25/0.30/0.36 m, missing-angle stop, limit switches kept. Logs `accel_<stamp>` -> rig-logs `excite_triple_accel/`.
- [SIM] With the a18 model's own low joint friction the arms run away (> 15000 deg/s, energy blow-up). With the joint friction from the ModelCheck_A18 fit (joint 2 x3.65, joint 3 x166) the energy saturates: 8 m/s^2 -> peak 5.2 J (1.6 E_UP), 1650 deg/s, cart up to 1.88 m/s, travel 0.25 m; 12 m/s^2 -> 18.7 J, 2550 deg/s, 2.37 m/s. So whether the energy chokes off on the rig depends on the real friction [HYP]. Hidden `--speed` flag kept to cap the cart if the motor drags.

## Follow-up (2026-12-03 15:25 local): first accel-only rig runs, pump starter fix
Barney ran `PendulumExcite3_accel.py` on the rig (fine timer detected, ceiling 3.0 m/s, accel 8). Both runs on rig-logs `excite_triple_accel/`.
- `accel_20261203_152335` (32 s): drew `pump` first and the cart never moved for 27 s [HW]. Cause: the encoders read 0 counts of noise at rest (cal noise std 0.00), so arm 1 rate was exactly 0 and the closed-loop drive `sgn(w1 cos th1)` stayed 0; the sign learner then flipped twice on a still arm. The sim hid it (1 count of encoder noise). 11 missing frames while still.
- `accel_20261203_152430` (12 s, Ctrl+C): chirp 1.52 -> 0.81 Hz. Cart +/-98 mm, sent speed <= 0.84 m/s, sent accel <= 7.4 m/s^2, track error <= 0.4 mm, 0 step glitches, 0 missing frames [HW]. Arms over the top within ~5 s: arms 2/3 turned 848/772 deg total, fastest arm 2900 deg/s, arm energy estimate up to 19 J (~6 x E_UP) at 11 s; arm 1 stayed under 90 deg.
- Fix (commit 3ca660c, pinned install tested; same change in `_hot` and `_accel`): pump starter. While arm 1 swings < ~3 deg, open-loop square-wave drive at 0.68 Hz until > ~8 deg, then closed loop as before; falling back to the starter after closed-loop pumping flips the sign (max 2 flips). [SIM] with quiet encoders (`tools/run_hot.py ... quiet`): pump starts and confirms sign +1 (swing 60-165 deg); sent accel <= 8.7 m/s^2 in the logs. Not yet re-run on the rig.
