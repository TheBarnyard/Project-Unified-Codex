---
type: decision
date: 2026-12-02
by: Barney
status: active
---
# Policies meant for the rig must keep the cart acceleration at or under 18 m/s^2

**Decision:** any trained policy that is to be run on the rig must never command more than 18 m/s^2 of cart acceleration. Training may punish going over or reward going slower; either way, an evaluation only passes if it stays at or under 18 m/s^2 (Barney, 2026-12-02).

**Why:** the cart motor (UIM5756PM + UIM344) stalls / jolts at about 16-18 m/s^2 reversals ([cart jolt debug](../debug/2026-11-05_cart-jolt-red-led.md)).

**How it is applied:** `engt481_rl_triple_a18` (`train.py --accel-pass 18`, default) tests the commanded acceleration = change of the cart speed command per 10 ms control step. [session](../sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md)

**Reaffirmed 2026-12-03 23:37 (Barney):** "also remember the max acceleration is 18 not 8". The 8 m/s^2 motor envelope of the first `RL_Triple_Rig` version was a Claude design choice from the 12-03 drag pulses, not a team decision; the rig18 version (2026-12-04) clamps every speed step to 17.5 m/s^2 (18 less 0.5 for timer rounding) and models the drive as strong as in November. The real cart slipped above about 11 N on 12-02/03, so it must be fixed before 18 m/s^2 policies run on it ([debug](../debug/2026-12-03_cart-falls-behind-at-speed.md)). [session](../sessions/2026/12/2026-12-02_1746_Barney_arm-bom-part-weights.md)

**Alternatives:** none chosen; the four a18 lanes compare a hard cap, an acceleration action, a penalty and a slower-pays-more reward.
