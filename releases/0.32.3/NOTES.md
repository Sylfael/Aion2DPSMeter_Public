# Aion2DPSMeter 0.32.3

# Aion2DPSMeter 0.32.3

Choose your overlay's columns, a new meaning for rDPS, and death counters that stay. Like every release, it has not run on Windows before you get it.

- **Pick your columns.** Settings → Meter → Rows → Columns: turn on or off crit, aDPS, rDPS, nDPS, HPS, Shield, Overheal, Top hit, uptime and share. DPS is always shown. Go minimal with DPS alone, or show everything (more columns need a wider overlay: drag its edge). Your current layout carries over.
- **rDPS now means what you brought to the fight:** your own damage plus what your buffs added to the others' hits. A pure damage dealer's rDPS equals their DPS; a buffer's goes above it. **nDPS** is unchanged: your damage minus what others' buffs added to it. The bars always follow DPS. Saved fights show the new rDPS too.
- **Shield** column: the damage your shields absorbed, per second (not counted in HPS).
- **Overheal** column: the healing that landed on full HP, as an amount and a share ("45.2k (18%)").
- **Top hit** column: each player's biggest hit of the fight, skill and amount ("Judgment 128k"). A multi-hit counts as one hit with all its strikes.
- **Death counters stay.** "dead" (red) while a player is down, then "died" or "died ×2" for the rest of the fight and after it ends. Before, a revive cleared it.
- "Damage + HPS" is now simply the HPS column: Shows is damage or healing, and a click on the party number still switches them.
- Fight details → Buffs draws its bars and orders its players by damage.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
