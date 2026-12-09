# Aion2DPSMeter 0.32.5

# Aion2DPSMeter 0.32.5

An estimate of when the boss goes down. Like every release, it has not run on Windows before you get it.

- **Time to kill.** During a boss fight the overlay's header shows "kill ~2:10" next to the frenzy timer: how long until the kill at the pace of the last minute. It turns yellow when, at that pace, the boss would reach its frenzy first.
- It shows after the first 15 seconds of the fight and updates as the fight goes on. Phases, adds and invulnerable moments make a boss's pace uneven, so it is rough early and firms up towards the end (on our recorded kills: typically within a fifth of the time left at half HP, and within a few seconds near the end).
- It hides in a very narrow overlay, like the next phase does.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
