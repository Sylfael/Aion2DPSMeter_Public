# Aion2DPSMeter 0.34.1

# Aion2DPSMeter 0.34.1

Brawler crit fix. Like every release, it has not run on Windows before you get it.

- **Brawler guaranteed crits.** The crit column of Fight details leaves out the hits of skills whose Specialty makes every hit a critical hit. Brawler skills were missing from that list, so a Brawler's crit rate read too high. They are now in it: Discharge Energy with Specialty 3 and its follow-up Shadowslicer (measured: every hit crits), Chain Fist with Specialty 5 in Rampage, and Ascending Blow, Surging Cleave and Flash Step with their "Critical Hit on hit" Specialty. Full Force stays counted: its Specialty crits only in Rampage, which the hit itself does not show.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
