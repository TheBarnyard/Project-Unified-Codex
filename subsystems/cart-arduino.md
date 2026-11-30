---
updated: 2026-11-30
updated_by: Barney (Claude, fine timing session)
---
# Cart and Arduino Mega

An Arduino Mega 2560 runs `Code/ArduinoSlave/ArduinoSlave.ino`. It drives the cart stepper, talks to the Pi on `/dev/ttyACM0` at 115200 baud, and handles the limit switches and the stop button.

- Input: a 4-byte step-rate command from the Pi.
- Output: cart position back to the Pi.
- ~~Stepper driver manual: `Manual_UIM5756PM.pdf` [?] confirm this is the driver in use.~~ Superseded 2026-10-29 by [session](../sessions/2026/10/2026-10-29_1513_Barney_hardware-datasheets.md): Barney confirmed the motor.
- Motor: UIM5756PM closed-loop integrated stepper, UIM344 pulse-direction controller built in (Barney, 2026-10-29). Datasheets, manual and wiring: [Hardware/Datasheets/UIM5756PM_Motor](../Hardware/Datasheets/README.md). ~~Microstep setting on the rig [?] (default 32).~~ 2026-11-12 CFG344 read: Micro-Stepping 4, so 6400 pulses = 8 turns and the pulley is 1 in pitch diameter (r 12.7 mm). 2026-11-05: DISTANCE_PER_6400_STEPS_M 0.638175 implies 8 microsteps with a 2.00 in pitch-diameter pulley [HYP]; confirm with CFG344.

## Known limits
- Speed is quantized by the stepper timer. Near 0.83 m/s one timer step (0.831 to 0.890 m/s) needs 5.9 m/s^2 in 10 ms, more than the controller's torque-limited acceleration, so the speed rounds back: an effective cap of about 0.83 m/s [HW]. See [debug](../debug/2026-10-27_double-swingup-aborts.md).
- 2026-11-30: optional fix for the quantization, `ArduinoSlave_Fine.ino` + `--fine-timing` (below): /8 timer makes speed steps 8x finer [SIM], untested on the rig.
- The Mega 3.3 V pin cannot power an ESP32-C3. See [gotchas](../gotchas.md).

## ArduinoSlave_Fine (2026-11-30, [session](../sessions/2026/11/2026-11-30_1501_Barney_fine-timing-swingup-arduinoslave.md))
- Copy of ArduinoSlave.ino (original unchanged) in ChatGPT-Pendulum-Project `claude/project-thread-6toffa` `DoubleSwingUp_Fine/ArduinoSlave_Fine/`, from a friend's AI.
- Command magnitude 1..65535 = /64 (125 kHz steps, as before); 0x10000 + top = /8 (1 MHz). 0x2FFFF = probe, replies `TMR8`, no enable. Motor enabled by the first motion/hold command; -1 disables.
- Fixes a latent ISR race in the original: `direction`/`position` are now volatile (direction int8_t) and position is copied with interrupts off [HYP: could corrupt a reported count, never seen].
- Old Pi scripts work unchanged with it. Used by `PythonMaster2_swingup_V2b_D_NewArms_Fine.py --fine-timing`. Not flashed yet ([open question 26](../open-questions.md)).

## UIM344 driver (2026-11-05, [cart jolt](../debug/2026-11-05_cart-jolt-red-led.md))
- Settings live in the motor (EEPROM), read/set only over its UART (connector pins 7 GND, 8 TX, 9 RX) with the Windows tool CFG344 in [Hardware/Datasheets](../Hardware/Datasheets/README.md): I_work (A), I_idle (%), Micro-Stepping, Max. Pos. Error (pulses), Ultra-quiet Speed (rpm), LPR. Motor powered, driver disabled; re-power after SET. Rig values [?].
- Red LED with the driver on = error. Position error above Max. Pos. Error = lockout (motor stops, red LED), cleared by disable/enable (script start resets the Mega) or power cycle.
- No alarm output on the connector, and `position` in ArduinoSlave is commanded pulses, so run logs cannot show a lockout or belt skip.
- Rated 2.8 A, 1.2 N m holding, rotor 300 g cm², 24-48 V (abs max 50 V), radial load 75 N max.
