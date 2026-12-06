# Aion2DPSMeter 0.31.0

# Aion2DPSMeter 0.31.0

rDPS everywhere, plus nDPS, and buff shares that cover far more of your party's buffs. Like every release, it has not run on Windows before you get it.

- **rDPS and nDPS on the overlay.** Settings → Meter → Rows → "Second DPS column": aDPS (as before), rDPS or nDPS. rDPS is your damage with each buff moved to the player who cast it; nDPS is your damage minus what other players' buffs added, what you did on your own. Both are estimates, for your party only, updated every few seconds during a fight; "—" where they cannot be worked out (solo, a dummy, no party seen).
- **Fight details.** The Damage tab's summary shows rDPS and nDPS once the fight ends, and the Buffs tab has a new nDPS column.
- **Every buff level counts.** Until now a buff only counted at the levels we had measured, so a Chanter's Mantra below level 20, a Templar's Fury at 16 or a Cleric's Chain of Torment at 12 added nothing. The game's own per-level values now fill every level; we checked them against the exact stat changes the game sends and they match. Light of Protection (Cleric) and Taunt's damage-tolerance cut (Templar) count too.
- Fewer "could not be sized" buffs: heals, shields and damage-over-time effects seen in newer fights are now known to leave other players' damage unchanged.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
