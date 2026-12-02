---
updated: 2026-11-20
updated_by: Ryan (Claude, TX3 check session)
---
# Hardware state

What is physically on the rig right now. Update this whenever you flash, rewire, or swap something, with the date.

| Part | Current state | Since | Source |
| --- | --- | --- | --- |
| TX1 (XIAO ESP32-C3, arm 1 encoder) | **XIAO replaced 2026-12-02 (Barney)**; flashed 2026-12-02 16:47 local with the Pi's legacy `ENGT481/.../TX1/TX1.ino` (sha256 f12f4246..., = 11-20 firmware zip: SENDER_ID 0, ch 6, master FC:B4:67:F6:50:F4). New MAC B0:A6:04:00:E2:54 (USB serial id, 2026-12-02) [HW]. ~~MAC 80:F1:B2:52:DE:90~~ (old board). On a custom PCB wired to the Mega; powered from Mega **5 V** into the XIAO 5V pin | 2026-12-02 | [session](sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md) |
| TX2 (XIAO ESP32-C3, arm 2 encoder) | Repo `TX2.ino`, reflashed. ~~e8:f6:0a:15:1b:48~~ Superseded 2026-11-20 by [TX3 check](sessions/2026/11/2026-11-20_1924_Barney_tx3-transmitter-check.md): TX2 was swapped to a new XIAO (Barney); new MAC AC:27:6E:7D:42:9C (USB serial id) [HW]. Being reflashed with repo `TX2.ino` (ID 1) 2026-11-20 [?]. LiPo battery, charged through the XIAO USB | 2026-10-27 | [angle dropouts](debug/2026-10-27_angle-dropouts.md) |
| TX3 (XIAO ESP32-C3, joint 3 encoder) | `TX3.ino` (TX2.ino with SENDER_ID 2), legacy ENGT481 checkout on the Pi. Probably flashed 2026-11-20 13:53 local (backup `~/PendulumFirmwareBackups/TX3_20261120_135326_yGNICi/`) [?]. Board MAC, power [?]. Collides with TX2 in slot 3 unless TX2 is on ID 1 | 2026-11-20 | [session](sessions/2026/11/2026-11-20_1924_Barney_tx3-transmitter-check.md) |
| Receiver (ESP32-WROOM, CP2102) | Original `Receivermaster` re-flashed after the framed test. [?] Which protocol version (6-byte unframed or v1 framed) is on it now | 2026-10-07 | [receiver](subsystems/receiver.md) |
| Mega 2560 | `ArduinoSlave` | [?] | [cart](subsystems/cart-arduino.md) |
| Cart motor | UIM5756PM closed-loop stepper, UIM344 controller built in. CFG344 read 2026-11-12: Micro-Stepping 4 (800 pulses/turn), LPR 1000, I_work 3.0 A, I_idle 100 %, Max. Pos. Error 1000 pulse, Ultra-quiet 4 rpm. Pulley 1 in pitch diameter (79.8 mm/turn) | 2026-11-12 (CFG344 read) | [datasheets](Hardware/Datasheets/README.md) |
| Cart motor supply | Bench supply, max 30 V / 5 A [?]; usually run at 24 V (2026-11-04 swings, unlabelled 11-11 tests), 30 V for the runs labelled "30V" on 2026-11-11; 2 A limit; draws up to 0.8 A (Barney, 2026-11-12). Bare-cart stall point is the same at 18, 24 and 30 V (12 V lower), so 24 V is fine (2026-11-12 sweep) [HW] | 2026-11-12 | [debug](debug/2026-11-05_cart-jolt-red-led.md) |
| Raspberry Pi | Raspberry Pi 4 Model B, 8 GB | 2026-10-29 (confirmed) | [datasheets](Hardware/Datasheets/README.md) |
| Arm 1 | New PLA arm (`arm_1_3dp`, 200 mm, 34.5 g printed). 2026-12-02: a machined 6061 arm 1 (drawing `arm_1.pdf`) exists with the new BT2.0 battery mount (Barney's photos); whether it is on the rig now [?]. Model: [arms](subsystems/arms-and-model.md). Pivots on the cart shaft at its small Ø8 hole. Hub = joint 2: shaft holder + 608, sensor mount + MT6701, ESP32 mount + XIAO (TX2), battery case + LiPo | 2026-10-27 | [arms](subsystems/arms-and-model.md) |
| Arm 2 | Old second arm. New `arm_2_3dp` (250 mm): clamps on the joint-2 shaft at its small hole; its hub electronics are for a future joint 3 (no shaft yet). Fitted on the rig? [?]. 2026-12-02 (Barney): arm 2 and arm 3 (`arm_3_3dp`, 300 mm) bodies are 3D printed in ABS, 20 % infill, 4 walls, each with arm 1's full hub kit (PLA mounts, 2 x 608, MT6701, XIAO, BT2.0 battery, shaft mount, screws); arm 2 carries the joint-3 shaft + collars + magnet, arm 3 has none. Model: [arms](subsystems/arms-and-model.md) | 2026-12-02 | [arms](subsystems/arms-and-model.md) |
| Track limits | About **1080 mm limit switch to limit switch** (Barney, 2026-11-04) [HW], so about ±540 mm from the middle if the cart starts centred. [?] Whether that is between the switch trip points (then subtract half the cart width for cart-centre travel) or the cart's own travel. ~~Limit switches must be more than 0.40 m from centre for current swing-up settings [?] unconfirmed~~ Superseded 2026-11-04 by [V2 arms fit session](sessions/2026/11/2026-11-04_1555_Barney_v2-arms-model-fit.md): measured | 2026-11-04 | [swing-up](subsystems/swing-up.md) |

Datasheets and pinouts for all parts: [Hardware/Datasheets](Hardware/Datasheets/README.md).

Backups: `~/Desktop/TX2Diag/TX2_backup_20261027.bin` on the Pi is TX2. The TX1 backup there may have been overwritten; re-back-up TX1.
