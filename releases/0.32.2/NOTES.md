# Aion2DPSMeter 0.32.2

# Aion2DPSMeter 0.32.2

A small one for the rDPS and nDPS columns. Like every release, it has not run on Windows before you get it.

- **rDPS and nDPS keep up with the fight.** With the overlay's second column on rDPS or nDPS, the values now refresh with the rest of the meter (as often as your Refresh rate setting allows) instead of once every 5 seconds.
- **The same numbers, worked out about three times faster.** The buff credit behind rDPS is computed the same way as before, to the last digit; it just costs the meter much less work, so the faster refresh costs less than the old one did. When the fight ends, the final numbers in Fight details are worked out once more over the whole fight, as before.
- During a fight the values can still move a little as the meter learns more (who is in the party, each player's double-hit rate); the end-of-fight numbers are the ones that count.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
