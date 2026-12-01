# Aion2DPSMeter 0.28.0

# Aion2DPSMeter 0.28.0

More control over the buff and recast panels. Like every release, it has not run on Windows before you get it.

- **Show when: Idle / Combat / In instance.** Settings → Overlays → Self buffs and Party recasts each have three boxes. A panel shows while any ticked state applies and fades out gently when none does. For example, tick **Combat** and **In instance** only: in a dungeon the panel stays up the whole time, and in the open world it fades away a few seconds after a fight. "Combat" follows the overlay's own fight (with "Boss fights only", trash does not count) and waits the overlay's idle delay before it ends, so the panel does not flicker between pulls. Placement mode (Ctrl+Shift+P) always shows the panels. All three boxes start ticked, so nothing changes until you untick one.
- **Charge counts on the party recasts.** Skills with charges (Healing Light, Recuperation, Ambush, Flash Slice, Marking Shot and others) show how many are left, for example "1/2", and the bar times the next charge. The game sends the charges left; the maximum comes from a table checked against our recordings. A party member's cooldown resets (a Blaze reset by Pyroclasm, a Condemnation reset on a crit) cannot be seen, so their bar still shows the normal expected time.
- **Self buffs: Duration left or On/Off, per buff.** Each chosen buff has a small switch: **Duration left** shows the countdown bar; **On/Off** just lights up while the buff is on.
- **"ended" goes away on its own.** A buff that ran out no longer shows "ended m:ss" forever: it goes back to "—" when you change instance, and outside a fight after the idle delay. The main overlay is unchanged: the last fight and its run time stay readable.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
