# Aion2DPSMeter 0.33.1

# Aion2DPSMeter 0.33.1

A fix for the Season 2 game client. Like every release, it has not run on Windows before you get it.

- **"Numbers may be wrong" is gone.** The Season 2 client changed the layout of three game messages (the end of a skill, a monster appearing, another player appearing). 0.33.0 could not read them, so the overlay showed the amber warning for everyone. 0.33.1 reads both the Season 2 messages and those of older recordings, checked on a full Season 2 session (every message read) and on all our Season 1 recordings (unchanged).
- **Monsters and players read in full again.** Six in ten monster appearances and every other player's appearance (class, gear) could not be read in Season 2; boss names, elites and the party checker's in-game details rely on them.
- **Dungeon names.** The Exploration modes of Krao Cave, Urugugu Canyon and Fire Temple now show their names in the run history and the party checker.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
