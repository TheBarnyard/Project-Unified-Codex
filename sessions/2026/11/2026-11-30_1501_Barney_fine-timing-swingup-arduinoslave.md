---
type: session
date: 2026-11-30
time: 15:01 (UTC)
member: Barney
ai: Claude project thread
topics: [swing-up, cart-arduino]
status: done
pages_applied: yes
transcript: transcripts/2026/11/2026-11-30_1501_Barney_fine-timing-swingup-arduinoslave.md
---
# Fine (/8) motor timing for the double swing-up and ArduinoSlave

## Goal
Barney: updated best double swing-up and updated ArduinoSlave.ino to test on the Pi, outside the main repo, with all the commands. Source: a friend's AI added an optional /8 Timer3 mode ("fine timing") to a double PythonMaster (V2b + Sensor Server based) and to ArduinoSlave.

## What happened
- Base = `PythonMaster2_swingup_V2b_D_NewArms.py` (2026-11-20, newest double; has `--model new|fit|b10..b50`, so V2b_D behaviour is inside it).
- Ported only the timer part into `PythonMaster2_swingup_V2b_D_NewArms_Fine.py` (generator `tools/make_fine.py`). The friend's Sensor Server / WebSocket angle source and DTR reset were NOT taken.
- `ArduinoSlave_Fine.ino` = friend's sketch + ISR fix (`volatile int8_t direction`, `volatile int16_t position`, position copied inside `noInterrupts()/interrupts()`).
- Code: TheBarnyard/ChatGPT-Pendulum-Project branch `claude/project-thread-6toffa`, folder `DoubleSwingUp_Fine/`, commit 8e1a054 (install link) / 7361981 (README). Copy in project files `DoubleSwingUp_Fine/`. Pi folder `~/Desktop/DoubleSwingUpFine`.

## Findings
- Protocol: magnitude 1..65535 = /64 (125 kHz step clock); 0x10000 + top = /8 (1 MHz). Probe 0x2FFFF -> reply `TMR8`, no motor enable. Script picks /8 when step rate >= 1e6/65536 Hz (about 1.5 mm/s); holds +/-65535 stay /64. [SIM]
- New sketch enables the motor on the first motion/hold command (old: any first 4 bytes). Old scripts behave the same with it. [SIM]
- Speed quantisation: worst speed error 0-1 m/s 41 mm/s (/64) -> 4.7 mm/s (/8); twin run rms 2.40 -> 0.31 mm/s. This should remove the ~0.83 m/s effective speed cap from timer steps noted in [cart-arduino](../../../subsystems/cart-arduino.md). [SIM]
- Compiles for ATmega2560 (avr-gcc 7.3 + ArduinoCore-avr): 3838 B flash. arduino-cli itself could not download the core in the cloud; the Pi does the real compile. [SIM]
- Fake Mega (`tools/fake_mega_test.py` + `fake_mega_fine.py`): all pass, incl. legacy sketch refusing the probe cleanly and the travel model matching step counts with streamed /8 commands. [SIM]
- Twin (NA same_3.5s, new arms, `tools/twin_fine_check.py`): new sketch flag off = identical runs to old sketch; clean 8/8 both; rig-like radio 15/115 (off) vs 16/125 (on) catches. Fine timing does not change catch rate in the twin; radio dominates. One `--fine-timing` run braked 4 mm past the 0.40 m soft limit after a cart-limit abort at -0.368 m (same seed off: just inside). [SIM]
- Twin gotcha: twin_runner sets `sys.argv = [script]`, so flags must be patched in (`FINE_TIMING = args.fine_timing` -> `True`).

## Dead ends
- arduino-cli core install in the cloud: downloads.arduino.cc blocked; used avr-gcc + ArduinoCore-avr from GitHub instead.

## Changed
- Code: ChatGPT-Pendulum-Project `claude/project-thread-6toffa` `DoubleSwingUp_Fine/` (8e1a054, 7361981).
- Firmware flashed: none yet (Barney to flash `ArduinoSlave_Fine` on the Mega).

## Open questions and next steps
- Rig: flash, probe, run with and without `--fine-timing`; does the cart step count stay right across /64 <-> /8 switches; smoother/quieter reversals? ([open question 26](../../../open-questions.md))
- Arm model choice still open (question 25).

## Added 15:27 UTC
- Barney asked for the angle diagnostic in the same folder: `AngleSensorDiagnostic.py` (unchanged copy, sha256 8516940a…) added to `DoubleSwingUp_Fine/`, commit 2bad10d. Install link now uses 2bad10d.

## First rig runs, 2026-11-30 10:25 and 10:35 local (added 15:50 UTC)
- `swingup_double_20261130_102541_391446.csv` and `..._103523_260785.csv` (Pi `~/Desktop/DoubleSwingUpFine/run_logs`, copies in project files `DoubleSwingUp_Fine/rig_runs_20261130/`). Both `--fine-timing` on (probe passed, so ArduinoSlave_Fine is on the Mega), model new, NA same_3.5s, sends 2.
- During the swing, the Mega counted the cart at -0.32 m and up to 1.0 m/s (speed limit; fine timing removes the old ~0.83 m/s quantisation cap), but arm 1 raw stayed exactly 3302/3305 and the joint within ±6 counts for the whole 0.7-0.8 s [HW log]. Aborts: k=68 joint frames missing; k=78 err 35.8°. Ctrl+C later.
- In RECOVER the joint swung >100° from ~0.9 s after swing start, while arm 1 stayed at exactly its hanging count until ~6.2 s (same timing in both runs) [HW log]. Radio ages 2-40 ms, valid; Pi loop <11 ms.
- Either the cart did not move during the swing or the angle readings froze; arm 1 (TX1) reading frozen or arm 1 jammed [HYP]. Asked Barney what the cart did, the motor LED, an AngleSensorDiagnostic hand-swing check of slot 1, and one run without `--fine-timing`.
- 15:49 UTC Barney: "the cart was moving, though not like it used to; it couldn't even damp the arms to settle" [HW]. Mega step counts match the integrated commanded speeds within 5 mm in both runs, so `--fine-timing` and ArduinoSlave_Fine did what was commanded [HW log]. Cause of the failures = arm 1 angle (slot 1) not following arm 1 (stuck at its hanging count ~6 s while the arms flailed); candidates: arm 1 magnet slipping on its shaft, MT6701/wiring, TX1 board [HYP]. Asked Barney for an AngleSensorDiagnostic hand-swing check of slot 1 before more swing runs.
- 15:51 UTC: run `swingup_double_20261130_105037_994542.csv` is INVALID (Barney: "my fault, something was in the way"); ignore it. Asked whether the obstruction could also explain arm 1 not moving in the two earlier runs [?].
- 16:00 UTC AngleSensorDiagnostic, motor off, Barney moved arm 1 90° and back, then arm 2 [HW]: slot 1 tracked smoothly 0 -> +101° -> 0 (8.3-13.2 s), so encoder/TX1/radio work. But from 4.5 to 8 s the joint moved 2-9° while slot 1 stayed exactly 3399, and the arm 1 hanging count crept 3302 (10:25) -> 3305 (10:35) -> 3399 (11:00). Lead: arm 1 hub slipping on its shaft (or magnet loose), so in fast runs the arm swings while shaft+magnet stay put [HYP]. Asked Barney to tighten the arm 1 hub/magnet and do a free-swing check (slot 1 should swing ±30° and return to the same hanging count). angle 1 drops ~3 % of frames in 1-7 frame bursts; TX3 (slot 3) off.
- 16:07 UTC free-swing diagnostic [HW]: arm 1 hanging count now 16324 (was 3399; hub/magnet re-seated, assumed). After release at ~9 s slot 1 swings ±20-25° about its start value for 20 s, so it tracks a free swing. Open: 3.6-6.6 s the joint moved up to 24° while slot 1 stayed exactly 16324 (Barney steadying arm 2, or arm 1 still slipping at first?). Next: swing-up without, then with `--fine-timing`.
- 16:50 UTC run `swingup_double_20261130_111126_932858.csv` (flag OFF, model new, same_3.5s) [HW log]: aborted "36° off the plan at 0.78 s", recover could not settle (Ctrl+C). Barney: set screws of arm 1 and the shaft collar show no slip. Same failure as the two `--fine-timing` runs, so not the fine timing.
  - Both angles sit still for ~0.9 s after swing start (raw_angle_1 exactly 16323, joint within 0.2°) while the Mega counts the cart to -0.297 m and back at up to 0.86 m/s; the plan expects arm 1 at -11° by 0.2 s. Then arm 2 swings ~100° while the cart is nearly still at -0.10 m.
  - Delay fit (new tool `DoubleSwingUp_Fine/tools/delay_fit.py`, ChatGPT-Pendulum-Project `claude/project-thread-6toffa` a8ca7aa): replaying the Mega cart count through the model with the cart shifted later by d, arm 2 rms over 2.5 s = 80° at d=0, 12° at d=0.96 s (111126); 102° at 0, 16° at 0.84 s (103523, flag on). So the arms respond ~0.9-1.0 s after the Mega's pulses: either the cart physically lags its pulses or the angle data is ~1 s old [HYP]. Pi side is real time (receiver uptime vs Pi clock offset constant, no superseded frames during the swing, radio ages 1-40 ms).
  - Arm 1 (slot 1) still sticks: within 0.2° for 4 s while the joint swings ±90°, then moves in small jumps (16316, 16318, ... 652, 868). Same as the 16:07 free-swing check, where lifting both arms in line moved the joint 24° and slot 1 not at all. Lead: magnet or sensor not turning with arm 1 even though the set screws hold [HYP].
  - Same signature as 2026-11-04 runs 151934/152746 (arm 1 frozen) and 161145 (both readings constant while 0.27 m commanded) in [cart-jolt debug](../../../debug/2026-11-05_cart-jolt-red-led.md).
  - Asked Barney: motor off, does slot 1 change while the hand moves arm 1, ~1 s later, or not at all; can the magnet turn on the shaft end; motor on, does the cart start at the SWING print or ~1 s later; motor LED; any CFG344/belt/pulley change since 11-20. Open question #27.
- 16:58 UTC CFG344 read by Barney [HW]: I_work 3.0 A, I_idle 100 %, micro-stepping 4, Max Pos Error 1000 pulses, ultra-quiet 4 rpm, LPR 1000; same as 2026-11-12. With Max Pos Error 1000 pulses (~0.10 m at 10027 pulses/m) the driver would lock out (red LED, cart stops) long before a 1 s lag (~0.3 m), so a real cart lag is unlikely unless the pulley or belt slips; late angle data is the lead [HYP]. Pi reader drains the port every cycle (`angle_protocol.read_latest` returns only with `in_waiting == 0`), so any delay would be in the TX/receiver chain. Asked Barney for the hand-move check in AngleSensorDiagnostic and to check the motor pulley set screw.
- 17:00 UTC Barney asked for a single swing-up test with ArduinoSlave_Fine and the /8 prescaler. Read etwan007/ENGT480 `experiment/legacy-pi-recovery` ba019f9 (Barney approved, read-only). New folder ChatGPT-Pendulum-Project `claude/project-thread-6toffa` `SingleSwingUp_Fine/` (commit aa06a6f, README 2143402; copy /mnt/project-files/SingleSwingUp_Fine/; Pi folder ~/Desktop/SingleSwingUpFine): `PythonMasterUpExpClaudeImproved_Fine.py` made by `tools/make_single_fine.py` from the unchanged original; `--fine-timing` = /8 for |f| >= 1e6/65536 Hz, probe after hanging calibration with motor off, hold/start commands stay /64, flag off = same commands as the original. Helpers copied unchanged from the same legacy folder.
  - [SIM] `tools/hil_single.py` runs the real script (only serial paths changed) against a fake ESP32 (protocol v1), fake Mega and pendulum plant in real time: 30 s runs caught and balanced 22.6-24.5 s with flag on/off and with the old sketch flag off; old sketch + `--fine-timing` stops before motor-on with a clear message and sends -1. With angle data 1.0 s late: IDENTIFY period 0.795 s, "swing shrinks -44%", swing-up runs into the 0.30 m soft limit. `tools/sim_fine_compare.py` (PUC single_sim, 20 seeds): /64 and /8 both 20/20 catches, same balance noise.
  - Rig to-do: arm 2 off; IDENTIFY should report ~0.86 s with a positive "swing shrinks"; a failed or negative IDENTIFY means slot 1 is sticking or late.
- 17:24 UTC Barney: "rebooting the Pi seemed to make it work", single swing-up test not needed [HW, no CSV yet]. So the ~1 s arm-response lag (open question #27) was probably on the Pi side, e.g. a leftover process holding a serial port [HYP, cause not found]. Advised `ps aux | grep -i python` before rebooting if it recurs; asked for CSVs of working runs with and without `--fine-timing`.
