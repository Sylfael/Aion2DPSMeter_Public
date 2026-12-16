# Aion2DPSMeter 0.33.0

# Aion2DPSMeter 0.33.0

Ready for Season 2. Like every release, it has not run on Windows before you get it, and nothing here has been checked against a Season 2 fight yet: send a recording if something looks off.

- **Combat Power entry checks.** Since Season 2 the game lets you into Expeditions and Transcendence by Combat Power instead of item level. The party checker now knows each dungeon's entry Combat Power from the official patch notes (Krao Cave 40K, Fire Temple 80K, Cradle of Nihility 180K / 220K, Submerged Life Temple 180K to 240K, and the others). An applicant below it fails, the room line shows "CP ≥ 180,000", and the CP cell turns red. The old item-level check is gone; your own rules still come first.
- **Dungeons opening later** (Hall of Illusion, Azure Breath Island, Chalice of Muspel, Mirror of Scarlet Desire) use the planned values from the Season 2 preview. Those may change, so a player below them gets a "check", not a fail.
- **Brawler.** Brawler skills now have their English names, and the Brawler is in the tracked skills picker.
- **Class changes.** The skills that no longer always crit in Season 2 (Overhead Slam, Judgment, Quick Slice, Dark Crush and their follow-ups) are no longer left out of the crit rate, and the party checker no longer asks for them. Ruinous Blow's new extra charge shows in the recast panel. The Undefeated Mantra, Light of Protection, Experienced Counterstrike and Fury count at their new, lower Season 2 values in rDPS.
- **Your Season 1 fights keep their numbers.** Saved fights and records from before the Season 2 maintenance are worked out with the Season 1 values.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
