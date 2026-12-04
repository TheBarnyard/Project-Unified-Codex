---
type: debug
status: open
opened: 2026-12-03
by: Barney (Claude)
subsystems: [cart-arduino, arms-and-model]
---
# Cart falls behind its steps at speed and never catches up (triple excite runs, 2026-12-02/03)

## Symptoms
- Triple excitation runs of 2026-12-02/03 (ChatGPT-Pendulum-Project branch `rig-logs`, folders `excite_triple/`, `excite_triple_hot/`, `excite_triple_accel/`): runs ended on a limit switch while the step count put the cart well inside the track. `hot_20261202_181835` lost about 0.34 m against the step count; the runs that ended on a switch lost about 0.4-0.5 m [HW].
- Example: `hot_20261202_181835` at 174.5 s, commanded 0 to 0.5 m/s at 9.2 m/s^2: the cart reached only 0.32-0.40 m/s and lost 0.07 m [HW].
- Red LED during these runs: not reported [?].

## Tests and results
Cart motion measured from the arms (arms used as accelerometers, RTS smoother with the cart acceleration error as a state, `cart_smoother.py`) and a following ratio per hard pulse (`pulse_follow.py`: 1,036 pulses of 3+ m/s^2 for 30+ ms with the arms under 450 deg/s; ratio = actual / commanded speed change; fail = under 0.85) [HW]:

| Grouping | Bins | Failed |
| --- | --- | --- |
| Commanded acceleration (m/s^2) | 3-5 / 5-7 / 7-9 / 9-11 / 11+ | 5 % (n 448) / 4 % (485) / 6 % (87) / 60 % (15) / 100 % (1) |
| Pulses of 7+ m/s^2, by peak speed (m/s) | under 0.3 / 0.3-0.5 / 0.5-0.65 / 0.65+ | 0 % (13) / 3 % (62) / 29 % (21) / 100 % (7) |
| Drive force needed (N) | under 5 / 5-8 / 8-11 / 11-14 / over 14 | 4 % / 2 % / 12 % / 52 % / 75 % |

- Slowing down fails like speeding up (9-11 m/s^2: 60 % each way).
- The arms count: in the accel chirp (`accel_20261203_152430`, 9.1 s and 11.5 s) the command was 0.81-0.83 m/s at 7-8 m/s^2 with the arms at 1,000-1,275 deg/s; their reaction raised the force needed to 20-25 N and the cart fell behind.
- Lost distance is never made up: after a slip the cart runs at the commanded speed again, offset, so losses add up.
- Force needed = (cart 0.91 + motor rotor 0.19 + arms 0.45 kg) x acceleration + the arms' swinging reaction.

## Compared with November
- 2026-11-11/12 ([cart jolt debug](2026-11-05_cart-jolt-red-led.md)): with the double the cart followed up to about 12 m/s^2 and stalled at 16-18 m/s^2 reversals (0.83-0.96 m/s); the bare cart reversed cleanly at 20-26 m/s^2 through 0.78 m/s, also with 0.387 kg added (about 25-30 N), and its stutters caught up by themselves [HW].
- Now it falls behind at 11-14 N and never catches up.

## Cause [HYP], not checked on the rig
The UIM5756PM corrects its own missed steps (UIM344 manual: "missing step self-compensation"; it stops and locks only past Max. Pos. Error, 1,000 pulses, about 100 mm of cart travel, in the 2026-11-12 CFG344 read). A lag inside the motor would be caught up a moment later, and the logs never show a catch-up. So the distance is most likely lost between the motor shaft and the cart: the pulley turning on the shaft (set screw) or the belt jumping teeth. Half the November force plus no catch-up both point to a grip that got weaker. The speed dependence also fits the motor's falling torque curve, so both may play a part. 18-30 V made no difference in November, which argues against a pure voltage limit.

## Ruled out (dead ends)
- Not the data: radio 99.6-100 % valid per joint in these runs, sample age p99 13-31 ms; the effect shows in the arms' own motion, not only in a position estimate.
- Not the slot swap (see [gotchas](../gotchas.md)): the pulse analysis uses the slots 1, 2, 3 rebuild (`rigdata.py`).

## Next (rig checks, in this order)
1. Marker line across the motor shaft, the pulley hub and the set screw. Run one hot or accel excite. A split line means the pulley turned on the shaft: tighten the set screw on the shaft flat, with thread lock.
2. Hold test: motor powered and holding still, push the cart along the track with a luggage scale. Moving or skipping teeth under about 15 N = mechanical slip.
3. Belt tension: deflection mid-span; tighten if the hold test made it skip.
4. UIM344 settings (CFG344): working current vs the motor rating, missing-step / Max. Pos. Error behaviour.
5. LED during a hard pulse: red when the cart falls behind?
6. Tape measure at the end of a run: real cart position vs the step count = distance lost.
After a fix: rerun an excite and `pulse_follow.py`; the 9-11 m/s^2 fail rate should drop. Until then plans and policies stay inside abs(a) <= 8 (1 - (v/1.0)^2) m/s^2, at least 2 (the `RL_Triple_Rig` motor envelope), see [params](../params.md). 2026-12-04: Barney set the limit at 18 m/s^2 for training ([decision 0005](../decisions/0005_rig-policies-under-18-m-s2.md)); the rig18 lanes assume the November drive, so these checks come before running any of their policies (18 m/s^2 needs about 29 N with the triple).

## Files
- ChatGPT-Pendulum-Project branch `claude/project-thread-7c7u79`, `RigAnalysis_1203/` (commit 2d1255f): `pulse_follow.py`, `drag.py`, `drag_scan.py`, `cart_smoother.py`, `plot_events.py`, `results/pulse_follow.json`, `results/drag_events.png`.
- Report: [Claude Doc "Triple rig logs 2026-12-02/03"](https://claude.ai/artifact/Sc744WZPzJT4siRNkJWChP), sections "Motor drag" and "Rig checks".
- Session: [2026-12-02_1746 follow-up 2026-12-03](../sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md).
