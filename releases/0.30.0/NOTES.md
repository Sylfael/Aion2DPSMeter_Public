# Aion2DPSMeter 0.30.0

# Aion2DPSMeter 0.30.0

Tidier buff and recast panels. Like every release, it has not run on Windows before you get it.

- **Only the buffs that matter.** Self buffs now hide a missing buff that nobody in your party can give you: its class is not in the party, or it is another class's self buff (Marking Shot's buff when you are not a Ranger, for example). A buff that is on you always shows. Settings → Overlays → Self buffs → "Only buffs your party can give" (on by default).
- The meter learns which buffs other players can give as they land on you, so a party buff it has not seen yet from someone else stays hidden until it does once.
- **A list per class.** Both pickers (Self buffs and Party recasts) have "List for": the General list, or a class. Give a class its own list (it starts as a copy of the General one) and it replaces the General list while you play that class. Classes without one keep the General list.
- **Party recasts show the skill.** Each row now starts with the tracked skill's icon, then the player's name, the bar in their class colour, so with two Chanters you see two Power of the Storm bars, not two class emblems. Rows are grouped by skill. Settings → Overlays → Party recasts → "Row icon" brings back the class emblem.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
