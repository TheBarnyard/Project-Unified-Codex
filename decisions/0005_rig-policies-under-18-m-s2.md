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

**Alternatives:** none chosen; the four a18 lanes compare a hard cap, an acceleration action, a penalty and a slower-pays-more reward.
