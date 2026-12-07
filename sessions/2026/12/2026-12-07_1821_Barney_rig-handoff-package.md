---
type: session
date: 2026-12-07
time: 18:21 (UTC)
member: Barney
ai: Claude project thread
topics: [arms-and-model, cart-arduino, receiver, encoders-and-transmitters]
status: done
pages_applied: yes
transcript: none
---
# Rig handoff package zip for an outside university team

## Goal
Barney needed, right away, one downloadable zip with all physical info on the rig (single, double, triple) for a team at another university: newest 3D model, every STL and CAD drawing, BOM incl. cart/bars, hardware and software connections/pinouts.

## What happened
- Built `ENGT480_Rig_Handoff_2026-12-07.zip` (75 MB, 536 files) in Claude project files `Handoff/`.
- Contents: README (gaps listed), BOM.md/.csv, CONFIGURATIONS.md, WIRING_AND_PINOUTS.md, SOFTWARE_CONNECTIONS.md; `3D_Models/ThreeArmModel` + `ArmAlu1Model` (2026-12-02); `CAD_and_Drawings/` (arm_1.stp, arm_1.pdf, printed STLs, cart/base visual meshes); PUC `Hardware/Datasheets/`; wiring diagram from etwan007/ENGT480 main ff6cf77 (`engt-docs/docs/project/hardware/img/circuit_image.*`); firmware copies (ArduinoSlave, ArduinoSlave_Fine, Receivermaster + angle_protocol.h, PlatformIO transmitters, ANGLE_PROTOCOL.md, angle_protocol.py, AngleSensorDiagnostic.py, physical_parameters.py).
- Privacy scan: no personal info, credentials or PC paths; team names only in credits.

## Findings
- Mega pins from `ArduinoSlave.ino` + the team diagram: D5 = PLS (OC3A, Timer3 toggle), D7 = DIR, D9 = ENA (LOW = enabled), motor COM = Mega 5V, limit switches D22/D27 and E-stop D23 (INPUT_PULLUP, to GND). Motor GND/TX/RX = CFG344 config UART only. [code + diagram]
- Mega reply = 2 bytes big-endian, low 16 bits of commanded step count. Command = int32 little-endian, step rate ~125000/N. [code]
- Team diagram (ENGT480 main) still shows LP653042 820 mAh LiPos on all three XIAOs; the rig now has TX1 on Mega 5 V and BT2.0 300 mAh cells in the arm hubs. It also draws the step wire touching Mega D18 (firmware uses D5 only). [?]
- Team docs: MT6701 SDA/SCL go to XIAO D4/D5, VDD to 3V3.
- ENGT480 main has a newer sensor path in development (sensor-server ESP firmware, ESP-NOW gateway, Rust WebSocket server, `Code/hardware_info.toml` sensor connect_type = websocket). Not what Barney's rig scripts use.
- Cart/base meshes in ThreeArmModel are visual meshes from the team's RL MuJoCo model (`engt481_rl.zip`), not dimensioned CAD. Base about 1512 x 180 x 138 mm, cart about 90 x 138 x 84 mm.

## Dead ends
- None.

## Decisions
- Cart, rail, belt, idler and bracket part numbers listed as unknown in the BOM rather than guessed.

## Changed
- Project files: `Handoff/ENGT480_Rig_Handoff_2026-12-07.zip`. No code, firmware or wiring changed.

## Open questions and next steps
- Rail, carriage, belt, pulley tooth profile and cart plate have no part numbers or CAD anywhere in the team's files: the mechanical team should add them (open question 34).
