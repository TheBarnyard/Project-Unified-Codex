---
updated: 2026-12-04
updated_by: Ryan (Claude, rig-mode RL and copy lanes)
---
# Key parameters

Constants and settings people keep needing. Each value has a source. Conflicting values are listed side by side, never overwritten.

## Cart motor (UIM5756PM / UIM344), read with CFG344 2026-11-12 [HW]
| Parameter | Value | Source |
| --- | --- | --- |
| Micro-Stepping | 4 (800 pulses per motor turn) | CFG344 read, [debug](debug/2026-11-05_cart-jolt-red-led.md) |
| Cart travel per pulse | 0.638175 m / 6400 = 0.0997 mm; 79.8 mm per motor turn | scripts' DISTANCE_PER_6400_STEPS_M |
| Pulley pitch diameter | 25.4 mm (1 in), r 12.7 mm (from the two rows above). Earlier pages assumed 2 in: superseded | derived |
| Motor speed at the cart's top speeds | about 590 rpm at 0.78 m/s, 720 rpm at 0.96 m/s | derived |
| Rotor inertia seen at the belt | 300 g cm² / r² = 0.19 kg | UIM5756PM drawing |
| Rated current / holding torque | 2.8 A / 1.2 N m | UIM5756PM drawing |
| I_work, I_idle | 3.0 A, 100 % | CFG344 read |
| Max. Pos. Error | 1000 pulse (lockout + red LED above it) | CFG344 read |
| Ultra-quiet Speed | 4 rpm | CFG344 read |
| LPR (encoder) | 1000 | CFG344 read |

## Cart drive limits measured from the triple excite runs (2026-12-03) [HW]
From 1,036 hard pulses (3+ m/s² for 30+ ms) in the 2026-12-02/03 rig logs, triple arms on; following ratio = actual / commanded speed change, fail under 0.85. Details: [debug](debug/2026-12-03_cart-falls-behind-at-speed.md), [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md).

| Measure | Value |
|---|---|
| Pulses that failed, by commanded acceleration | 4-6 % at 3-9 m/s², 60 % at 9-11 (n 15), 100 % above 11 (n 1) |
| Pulses of 7+ m/s² that failed, by peak speed | 0 % under 0.3 m/s, 3 % at 0.3-0.5, 29 % at 0.5-0.65, 100 % at 0.65+ (n 7) |
| Failed, by drive force needed | 12 % at 8-11 N, 52 % at 11-14 N, 75 % over 14 N |
| Force needed | (cart 0.91 + rotor 0.19 + arms 0.45 kg) x acceleration + the arms' reaction |
| Lost distance | never made up; runs ending on a limit switch lost 0.3-0.5 m vs the step count |
| ~~Motor envelope used for plans and RL (`RL_Triple_Rig`)~~ | ~~abs(a) <= 8 (1 - (v/1.0)²) m/s², at least 2 m/s², per 10 ms step; plans use 85 % of it [SIM] design choice~~ Superseded 2026-12-04 by [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md): Barney, "the max acceleration is 18 not 8" ([decision 0005](decisions/0005_rig-policies-under-18-m-s2.md)); still `--env-a 8 --env-vtop 1.0` for a cart that slips |
| Rig limit in the RL training (`RL_Triple_Rig` rig18, 2026-12-04) | every 10 ms speed step clamped to abs(a) <= 17.5 m/s² (the 18 rule less 0.5 for /8 timer rounding), flat; pass test still commanded <= 18 m/s² |
| ~~Rig-sim drive model (`RL_Triple_Rig` rig mode)~~ | ~~force cap F0 (1 - (v/V0)²), F0 20-26 N, V0 0.85-1.05 m/s, slips when 0.04-0.07 m/s behind [SIM], set from the pulses above~~ Superseded 2026-12-04 by [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md): now `--rig-drive weak`; the default is `healthy` below |
| Rig-sim drive model, rig18 (2026-12-04) | `healthy` (default) = the November cart: F0 40-48 N, V0 1.5-1.8 m/s (29-38 N at 0.8 m/s); robust lane 34-48 N, 1.35-1.8 m/s; `weak` = F0 20-26 N, V0 0.85-1.05 m/s (the 12-03 pulses). Moving mass 1.61 kg, so 18 m/s² needs about 29 N plus the arms' reaction [SIM] |

Conflict with November (same motor, double arms or bare cart): followed to about 12 m/s², stalled at 16-18 m/s² (2026-11-11); bare cart clean to 20-26 m/s² at 0.78 m/s, 25-30 N (2026-11-12). See [open questions](open-questions.md) #32.

## Communication
| Parameter | Value | Source |
| --- | --- | --- |
| Receiver to Pi serial | `/dev/ttyUSB0`, 921600 baud, 100 Hz | `Receivermaster.ino` |
| Debug receiver variant | 115200 baud | `DebugReceiverMaster` |
| Mega to Pi serial | `/dev/ttyACM0`, 115200 baud | `ArduinoSlave.ino` |
| ESP-NOW rate per transmitter | 200 Hz | `TX1.ino`, `TX2.ino` |
| Encoder raw range | 0 to 16383 (MT6701, 14-bit, I2C) | TX firmware |
| Stale angle marker (6-byte format) | 0xFFFF | `Receivermaster.ino` |
| Fault trip | 10 consecutive misses (about 135 ms outage) | 2026-10-27 dropout logs |

## Calibration
| Parameter | Value | Source |
| --- | --- | --- |
| Single pendulum upright raw value | **CONFLICT:** 10687.7 in `PythonMaster.py` vs about 8994 if raw 802 is the free-hanging reading (about 37 deg apart) | Code vs 2026-10-07 bench. Unresolved, see [open-questions.md](open-questions.md) |
| Single upright raw value, auto-calibrated each run (hanging + 8192) | 11716-11978 counts on 2026-10-16, 11945-11948 on 2026-10-27 [HW] | `PythonMasterUpExpClaudeImproved.py` run logs |

## Single pendulum model and gains (`PythonMasterUpExpClaudeImproved.py`)
| Parameter | Value | Source |
| --- | --- | --- |
| m, M, l, I (code) | 0.260 kg, 0.969 kg, 0.05 m, 0.003 kg m² | script lines 168-177 |
| Arm w0 | **CONFLICT:** 5.911 rad/s (1.063 s) from the code's m, l, I vs **7.09-7.47 rad/s (0.84-0.89 s) measured** by IDENTIFY in 20 rig runs [HW] | open question 9 |
| I used for LQG after IDENTIFY | 0.001634-0.001888 kg m² | rig logs [HW] |
| LQR | Q = diag(40, 5, 150, 60), R = 1, applied ×2; K ≈ [51.7, 7.24, -10.8, -12.1] after IDENTIFY | [Math/Single 4](Math/Single/04_lqr.md) |
| Balance-only scripts LQR | Q = diag(5, 5, 5, 5), R = 1, ×2; K = [35.5, 6.27, -2.06, -4.29] | `PythonMaster.py`, `PythonMaster_auto.py` |
| Kalman | Q_N = 0.5 I4, R_N = 0.01 I2 | script line 230 |
| Swing-up | accel 6 m/s², speed 0.6 m/s, energy gain 4, target 1.03 (adapts 0.97-1.30) | [Math/Single 7.9](Math/Single/07_swing_up.md#79-every-swing-up-constant) |
| Catch window | 0.30 rad, 3.5 rad/s, e 0.95-1.15, cart < 0.12 m | same |
| Cart limits | LQG gives up at 0.22 m, soft stop 0.30 m; LQG clips 0.8 m/s, 15 m/s² | same |

## Double pendulum model ratios (normalized by M11 = J1cm + m1 c1^2 + m2 L1^2)
| Set | P1 | P2 | J2r | H | B1 | B2 | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Previous ratios | 5.22342 | 2.01257 | 0.414 | 0.395 | | | Swing-up CSV config row, 2026-10-27 |
| SysID with new arm 1 | 5.107 | 1.864 | 0.389 | 0.384 | 0.100 | 0.0049 | `apply_sysid.py`, 2026-10-27 |
| Fit to 5 swing-ups | 5.164 | 1.802 | 0.391 | 0.392 | 0 | 0.114 | Swing window fit, 2026-10-27 [HYP] B2 about 20x the SysID value |

Implied joint-2 distance H/P2 (must equal L1 = 0.200 m): previous ratios 0.196 m, SysID new arm 1 0.206 m, swing fit 0.218 m. Found 2026-10-29, [math-folder session](sessions/2026/10/2026-10-29_1448_Barney_math-folder.md); see open question 15.

## Double controller gains (recomputed 2026-10-29, identical to the scripts)
| Controller | Gain | Source |
| --- | --- | --- |
| `PythonMasterDouble-Claude.py` (= `PythonMaster2_auto_improved.py`) balance, SYSID ratios, 9 ms | K = [-192.219, -4.407, 283.906, 32.818, 20.537, 21.304, 0.418] on [θ1, ω1, θ2, ω2, x, v, a_prev] | [Math/Double 4.5](Math/Double/04_balance.md#45-the-gains-and-what-they-mean); rig log `balance_double_20261021_161621` identical |
| `PythonMaster2_swingup.py` balance after the swing (swing-fit ratios, B2 0.03, staircase model) | K = [-138.669, 0.414, 232.784, 28.190, 20.548, 21.318, 0] | [Math/Double 4.11](Math/Double/04_balance.md#411-generation-3-the-balance-after-a-swing-up) |
| `PythonMasterMath2.py` / `PythonMaster2_auto.py` (gen 1, force model) | Kd = [-165.773, -2.682, 240.538, 27.067, 10.742, 15.810], applied x1.5 | `control_matrices2.txt` |
| Swing observer, per arm | [0.512, 18.21] per rad of angle innovation | [Math/Double 5.7](Math/Double/05_swing_up.md#57-estimating-the-state-during-the-swing) |
| V2 swing observer (`PythonMaster2_swingup_V2.py`, SWING_DISTURBANCE 3) | [0.726, 45.47] | computed 2026-11-04 |
| V2b swing observer (`PythonMaster2_swingup_V2b.py`) | time-varying: noise = 3 counts + SWING_TIMING_NOISE_MS 3.0 × arm speed; SWING_DISTURBANCE 10; gain about [0.74, 35] for a slow arm, [0.011, 0.53] at 10 rad/s; repeated readings skipped. SWING_ACCEL_M_S2 4 (V2: 5) | [debug](debug/2026-11-04_v2-swingup-radio-timing.md) |
| Radio frame age, 2026-11-04 (excite and swing runs) | TX1: 11 % of frames ≥ 10 ms old, 0.25 % ≥ 50 ms; TX2: 5 %, 0.2 %; hidden spread in true age about 2-3 ms [HW] | [debug](debug/2026-11-04_v2-swingup-radio-timing.md) |

## Swing-up limits (double, as of 2026-10-28)
| Parameter | Value |
| --- | --- |
| CART_ACCEL_MAX | 16 m/s^2 |
| MOTOR_TOP_SPEED | 1.0 m/s |
| PLAN_TRACK_M | 0.30 (0.25 in the swingfit plan) |
| SWING_CART_ABORT_M | 0.36 |
| TRACK_SOFT_LIMIT_M | 0.40 |
| Track, limit switch to limit switch | about 1080 mm (±540 mm from the middle), Barney 2026-11-04 [HW] |
| PLAN_SPEED (latest plan) | 0.60 m/s |

## New arm 1 estimate (CAD, not measured)
~~106.6 g, CoM 46.1 mm from pivot, Izz about pivot 5.99e-4 kg m^2. Do not use for control; it does not match the rig. Weigh the real arm.~~ Superseded 2026-10-29 by [new arms model session](sessions/2026/10/2026-10-29_1559_Barney_new-arms-model.md): that estimate came from photos only.

## New arms mass properties (STLs + measured weights, 2026-10-29)
~~First version (pivot wrongly placed at the hub): arm 1 98.1 g, CoM 52.2 mm, Izz 6.07e-4 kg m², period 0.691 s; arm 2 107.1 g, 66.3 mm, 1.069e-3; link 1 with joint-2 shaft in its tip 124.6 g, 83.6 mm, 1.668e-3.~~ Superseded 2026-10-29 17:21 UTC by Barney's correction in the [same session](sessions/2026/10/2026-10-29_1559_Barney_new-arms-model.md): each arm pivots on its small Ø8 hole; the hub electronics measure the next joint.

Model from the team STLs and Barney's weights; LiPo (14 g) and MT6701 board (1.5 g) assumed. Frame: origin on the arm's own pivot (small Ø8 hole), x toward the hub (down when hanging). Link 1 = arm 1 with its hub parts (cart shaft on the axis, left out). Link 2 = arm 2 with its hub parts plus the joint-2 shaft (8x100, 39.2 g), collar, magnet and arm 1's bearing inner ring, because that shaft is clamped in arm 2's small hole.

| Body | Mass | CoM from own pivot | Izz about pivot | Izz about CoM | Hanging period |
| --- | --- | --- | --- | --- | --- |
| Arm 1 alone = link 1 (200 mm) | 98.1 g | 147.8 mm | 2.484e-3 kg m² | 3.40e-4 kg m² | 0.830 s |
| Arm 1 with joint-2 shaft parts in its hub, no arm 2 | 148.1 g | 165.4 mm | 4.482e-3 kg m² | 4.31e-4 kg m² | 0.858 s |
| Arm 2 alone (250 mm, same mounts, arm mass scaled by volume, no shaft in its hub) | 111.9 g | 186.5 mm | 4.506e-3 kg m² | 6.17e-4 kg m² | |
| Link 2 = arm 2 + joint-2 shaft parts | 161.8 g | 128.9 mm | 4.507e-3 kg m² | 1.818e-3 kg m² | |

Ratios ([Math/Double 1.5](Math/Double/01_variables.md#15-the-ratios-what-the-scripts-and-system-id-really-use) definitions) [?]:
| Set | P1 | P2 | J2r | H |
| --- | --- | --- | --- | --- |
| Model, new arm 1 + new arm 2 | 5.233 | 2.329 | 0.503 | 0.466 |
| Model new arm 1 + team's arm 2 constants (0.210 kg, 0.106 m, 0.00197564 kg m²) | 5.192 | 2.045 | 0.398 | 0.409 |

**Fitted on the rig, both V2 arms (2026-11-04, Barney, [V2 arms fit session](sessions/2026/11/2026-11-04_1555_Barney_v2-arms-model-fit.md)) [HW]:** from PendulumExcite run `excite_20261104_093436` (2139 s). Use this set for the V2 arms:
`SYSID_RATIOS = {"P1": 5.2253, "P2": 2.0148, "J2r": 0.4506, "H": 0.4027, "B1": 0.0182, "B2": 0.0138}`.
Held-out 3 s prediction error (median RMS arm 1 / arm 2): 1.7 / 2.7 deg, against 5.0 / 7.9 (sysid 2026-10-27), 5.8 / 8.4 (swingfit 2026-10-27) and 9.1 / 12.5 deg (STL model above). Check: H/P2 = 0.200 m = the real arm 1 joint distance. The STL model gets P1 right, but its arm-2 terms (P2, J2r, H) are 12 to 16 % too high. Fit files: `V2ArmsFit/` on branch `claude/project-thread-74rdr9` of `TheBarnyard/ChatGPT-Pendulum-Project`.

Rig check: single IDENTIFY period 0.84-0.89 s [HW] vs 0.830 s (shaft out) / 0.858 s (shaft in) here. Source: `build_arms_v3.py` in the [viewer](https://claude.ai/artifact/8SnLwfoxa9DyULJxHKt21b) download and `/mnt/project-files/NewArmModel_v2/` (Claude project).

## Barney's arm estimates (2026-11-20) [HYP]
From the parts list, with the hub parts placed from each arm's END shaft ([session](sessions/2026/11/2026-11-20_1855_Barney_newarms-double-triple-scripts.md)): bar 34.5 g per 200 mm, 2x608 bearings 23.6 g + shaft 39.2 g + 2 collars 11.0 g on the end axis (arms 1, 2), rest of hub 57.1 g centred 29.1 mm inboard (k 12 mm assumed). Joint shafts counted in the arm below.

| Arm | Length | Mass | CoM from own pivot | Izz about CoM | Hanging period |
| --- | --- | --- | --- | --- | --- |
| 1 | 200 mm | 165.4 g | 169.1 mm | 3.586e-4 kg m² | 0.856 s (rig 0.84-0.89 s [HW]) |
| 2 (with joint-3 shaft) | 250 mm | 174.0 g | 209.5 mm | 6.692e-4 kg m² | 0.958 s |
| 2 without shaft/collars | 250 mm | 123.8 g | 193.0 mm | 5.534e-4 kg m² | 0.933 s |
| 3 (no shaft/collars) | 300 mm | 132.5 g | 228.8 mm | 9.385e-4 kg m² | 1.023 s |

Conflict: as a double these give P1 5.210, P2 3.026, J2r 0.689, H 0.605; the 2026-11-04 rig fit above gives 5.225, 2.015, 0.451, 0.403. Arm 1 agrees; arm 2's first moment is about 50 % higher than the fit, and the 3 s prediction error on the 11-04 run is 13.7 / 19.0 deg vs 1.7 / 2.7. See [open questions](open-questions.md) #25. Used by `PythonMaster2_swingup_V2b_D_NewArms.py` (`--model new`) and `PythonMaster3_triple_NewArms.py`.

## Aluminum arm 1 model from the drawing (2026-12-02) [SIM]
Rev 2 (same day): 6061 body from the CAD `arm_1.stp` (30 553 mm³, 82.5 g at 2.70 g/cm³; the `arm_1.pdf` drawing body agrees within 0.5 %) + every part, prints PLA at 1.24 g/cm³ (PLA confirmed by Barney), shaft mount `arm_shaft_holder-v2` 4.31 g, two 1/4 in thin velcro ties. Arm frame: X from the pivot toward joint 2 (200 mm), Z + toward the shaft mount / arm 2. Files: Claude project folder `ArmAlu1Model/` (`out/mass_properties.json` has full tensors). [Session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md).

| Body | Mass | CoM from pivot (X, Z) | I about pivot (swing) | I about CoM (swing) | Hanging period |
|---|---|---|---|---|---|
| Arm 1 link (turns with arm 1) | 144.61 g | 134.72 mm, 1.06 mm | 3.3440e-3 kg m² | 7.1921e-4 kg m² | 0.831 s |
| Joint-2 shaft assembly (shaft, 2 collars, magnet, 2 inner rings; turns with arm 2) | 46.37 g | 200.00 mm, 7.52 mm | 1.8559e-3 | 1.135e-6 | |
| Both rigid (arm 2 off) | 190.98 g | 150.57 mm, 2.63 mm | 5.1999e-3 | 8.6996e-4 | 0.853 s |

Rev 1 (drawing body, modelled 5.0 g shaft mount, thick 1/2 in strap) gave 146.40 g / 192.76 g. Not yet put into the double/triple ratios or the `_Alu` scripts.

## Three-arm model: printed arms 2 and 3 + aluminum arm 1 (2026-12-02) [SIM]
Arms 2 and 3 are ABS prints (20 % infill, 4 walls, Barney 2026-12-02) with arm 1's full hub kit; arm 3 has no shaft, collars or magnet. Printed body mass from a slicer-style layer model calibrated x 1.094 to the weighed 34.5 g printed arm 1. Assumes 10 brass M3 heat-set inserts per printed arm [?] and 34 mm arm spacing (flush with the shaft end). Files: Claude project folder `ThreeArmModel/`; [viewer](https://claude.ai/artifact/KpJcjK1SyNkYSGbnZW2zoo); [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md).

| Arm | Body | Arm alone | CoM from own pivot | I about CoM (swing) | I about pivot |
|---|---|---|---|---|---|
| 1 | 6061, 82.49 g (CAD) | 144.61 g | 134.72 mm | 7.192e-4 kg m² | 3.344e-3 kg m² |
| 2 | ABS print, 34.84 g [?] | 100.47 g | 188.86 mm | 5.830e-4 | 4.166e-3 |
| 3 | ABS print, 40.74 g [?] | 113.67 g | 230.10 mm | 9.521e-4 | 6.971e-3 |

Joint-N shaft assembly (shaft 50 mm, 2 collars + set screws, magnet, 2 bearing inner rings) 46.37 g, in the hubs of arms 1 and 2; it turns with the next arm. Triple links (`out/triple/links.json`, `triple_pendulum.xml`):

| Link | Contents | Mass | CoM from its pivot | I about CoM | I about pivot |
|---|---|---|---|---|---|
| 1 | arm 1 | 144.61 g | 134.72 mm | 7.192e-4 kg m² | 3.344e-3 kg m² |
| 2 | arm 2 + joint-2 shaft assembly | 146.83 g | 129.22 mm | 1.716e-3 | 4.168e-3 |
| 3 | arm 3 + joint-3 shaft assembly | 160.04 g | 163.43 mm | 2.697e-3 | 6.972e-3 |

Total 451.5 g. Conflicts with Barney's 2026-11-20 estimates above for arms 2 and 3, see [open questions](open-questions.md) #29.

## Three-arm model fitted to the rig logs (2026-12-03) [HW]
Output-error fit to the 8 triple excitation runs of 2026-12-02/03 (41 min; 700 one-second windows fitted, 951 held out), receiver slots 1, 2, 3. Ratio form, everything per J1 = 0.0156 kg m² (arm 1 about its pivot), hanging-frame absolute angles. File: ChatGPT-Pendulum-Project branch `claude/project-thread-7c7u79` `RigAnalysis_1203/results/oe_fit.json` (commit 2d1255f); used as `model/params.json` 'triple' and `model/triple_pendulum.xml` in `RL_Triple_Rig`. [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md)

| Parameter | Fitted | CAD three-arm model above |
|---|---|---|
| Pg1 / Pg2 / Pg3 (gravity first moments / J1) | 5.175 / 3.680 / 1.531 | 5.177 / 3.776 / 1.675 |
| H22 / H33 | 0.880 / 0.407 | 0.907 / 0.446 |
| H12 / H13 / H23 (derived) | 0.736 / 0.306 / 0.383 | 0.755 / 0.335 / 0.419 |
| Joint viscous damping b1 / b2 / b3 | 0.083 / 0.003 / 0.018 1/s | 0.010 / 0.008 / 0.008 1/s |
| Joint dry friction c1 / c2 / c3 | 0.153 / 0.007 / 0 rad/s² (c1 = 0.0024 N m) | 0 |
| Cart travel / step count | 0.982 | 1 |
| Cart lag (first order) | 4.6 ms | - |
| Angle offsets in the gravity term | 0.04 / 0.04 / 0.08 deg | 0 |

Median prediction error 0.5 s ahead on the 951 held-out windows, arms 1/2/3: swings under 90 deg CAD 0.59/0.56/0.69 deg, fitted 0.23/0.28/0.44 deg; swings of 90 deg or more CAD 1.33/1.37/1.51, fitted 0.49/0.65/1.16. ~~The 2026-12-02 ModelCheck_A18 errors (6/9/9 deg)~~ Superseded 2026-12-03 by [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md): those were the receiver slot swap ([gotchas](gotchas.md)), not the model.

Check on the 2026-12-09 swing-up logs (2026-12-11, Ryan/Claude, [session](sessions/2026/12/2026-12-09_1435_Barney_triple-rig-slot-guard.md)) [HW]: 38 unweighted runs, median 0.5 s error CAD 1.77/2.04/2.16 deg vs this fit 0.95/1.06/1.65; a refit (Pg 5.137/3.628/1.529, H22 0.864, H33 0.402, c1 0.181) was no better, so this fit still holds. 9 runs with an extra battery on arm 3: Pg3 1.876, H33 0.512 (= +~25 g at the arm-3 tip).

## Triple rig-mode controllers and estimator (2026-12-04) [SIM]
From the cloud tests in [debug/2026-12-04_rig-mode-rl-slow.md](debug/2026-12-04_rig-mode-rl-slow.md) (Ryan/Claude); code ChatGPT-Pendulum-Project `claude/project-thread-7c7u79` `RL_Triple_Rig/`, commit 1119ed7.

| Parameter | Value | Source |
|---|---|---|
| Balance LQR with averaged cart position (LQI-style) | state [th1 w1 th2 w2 th3 w3 x v x_lp], acc = -K z, joint angles as in `plan_expert.state()`; x_lp' = (x - x_lp) / 4 s with x = step count; Bryson 0.05 m on x_lp, command weight 2 m/s^2. K = [-288.28, -10.24, 821.31, 43.20, -655.61, -77.61, -13.77, -17.35, -15.31] | `imitate_rig.lqr_with_xlp`, rig-fitted model |
| Its result in the rig sim | 19 of 24 strict with +-0.25 deg calibration error (12 of 24 without x_lp); command weight 1: 15 of 24 | session 2026-12-04 |
| `RigObserver` smoothing s | env default 20 (keep: rig18 configs rely on it); copy lanes 5 (`--rig-obs-s 5`). Arm-3 rate noise about 0.07 rad/s at 20, 0.011-0.04 rad/s at 5 | session 2026-12-04 |
| Swing-up TV-LQR cart weight in the rig sim | 0.10 m (Bryson; `imitate_rig.py --plan-cart-m`); `plan_expert.py` uses 0.25 m, which lets the cart drift 0.1-0.25 m at the catch. 34 vs 26 of 40 new starts | session 2026-12-04 |
| Copy-lane extra input | x_lp / 0.36 as the last observation (`--x-lp-obs 4`); every step x_lp += (x_steps - x_lp) min(1, dt / 4); env lane 25 inputs, accel 26 | `RL_Triple_Rig/README.md` |

## Aluminum arm 1, hypothetical (2026-11-30) [SIM]
~~Masses below~~ Superseded 2026-12-02 by the drawing model above: the real body is the truss in `arm_1.pdf` / `arm_1.stp` (82.5 g), not the printed STL shape (138.9 g). The 11-30 table is kept for the script history.

`arm_1_3dp` machined from 6061-T6511 (2.70 g/cm³) in the STL's shape (51 445 mm³, solid); everything else on arm 1 and arm 2 unchanged. Swapped into the 2026-11-20 arm 1 above ([session](sessions/2026/11/2026-11-30_1806_Barney_aluminum-arm-1.md), `DoubleSwingUp_Alu/tools/alu_values.py`).

| | Printed | Aluminum |
|---|---|---|
| Main arm part | 34.5 g | 138.9 g |
| Arm 1 | 165.4 g, CoM 169.1 mm, Icm 3.586e-4 kg m² | 269.8 g, CoM 142.2 mm, Icm 1.1305e-3 kg m² |
| Hanging period arm 1 alone | 0.856 s | 0.831 s |
| P1 / P2 / J2r / H, new values | 5.210 / 3.026 / 0.689 / 0.605 | 5.401 / 2.691 / 0.613 / 0.538 (`--model alu`) |
| Same, 11-04 fit (J1 0.01205 assumed) | 5.225 / 2.015 / 0.451 / 0.403 | 5.415 / 1.792 / 0.401 / 0.358 (`--model alufit`) |
