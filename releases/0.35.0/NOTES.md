# Aion2DPSMeter 0.35.0

# Aion2DPSMeter 0.35.0

Class overlay: your own cooldowns and buffs, where you want them. Like every release, it has not run on Windows before you get it.

- **Class overlay (new, off by default).** Settings → Overlays → Class overlay. A strip of tiles for the skills you pick, in the style of the game's skill bar: the icon, a cooldown sweep, the seconds left, the charges (`1/2`) and, if you want, how many times you used it. The cooldown is the one the game sends with your own cast, so your cooldown reduction is in it. After the skills, the buffs you pick light up with their seconds left.
- **Buff gauges.** Up to four gauges, each tracking one of your buffs as a bar or a ring that drains smoothly from the moment it lands to the moment it ends, and restarts when it is refreshed.
- **Place everything where you want.** Press Ctrl+Shift+P: the overlay covers your screen while you drag the strip and each gauge anywhere on that monitor (a bar gauge also by its right edge). Outside of that, it takes only the room its pieces need and never takes a click. It is all one window, so it costs about as much memory as one panel.
- **Per class, Brawler first.** Each class keeps its own lists. The Brawler comes ready: Exploding Fist, Ascending Blow, Full Force and Focused Block; Martial Spirit (Ground Smash's 3 s buff), Phantom, Pulverize and Ferocity, with Gauge 1 on Martial Spirit. Rampage casts count for the normal skill.
- Not yet: a cooldown that a proc resets or shortens after the cast keeps counting until your next cast of it.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
