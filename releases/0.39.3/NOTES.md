# Aion2DPSMeter 0.39.3

# Aion2DPSMeter 0.39.3

Three new overlay layouts, the game's own names on every follow-up skill and theostone, and a real cause found for the Class overlay's stutters. Like every release, it has not run on Windows before you get it.

- **Three new layouts** (Settings → Appearance → Layout, size and icons → Overlay layout). Your theme, columns, sizes and icons work in all of them; Classic stays the default.
  - **Ledger:** exact numbers in ruled columns, with the damage as a thin line under each row.
  - **Scoreboard:** big DPS figures on solid plates, with class-coloured tiles.
  - **Focus:** your own numbers large on top with the gap to the players above and below you, and the party as a compact list.
- **Fewer stutters with the Class overlay.** Since 0.36.0 its window changed size by a few pixels on every skill press and every cooldown that ended, right over the game. It no longer does. It also redraws about 5 times a second instead of 32, and you can choose the rate (Settings → Class overlay → Redraws). I could not time the game itself, so please tell me whether the stutters are gone.
- **Panels that list your buffs** no longer shrink and grow with each one.
- **The overlay needs about a quarter less work per update** in big fights.
- **Real names.** "Flurry chain 2", "Snipe chain 3" and the like now read Torrent, Spiral Arrow, and so on, and theostones show their name (Tassin's Command) instead of a number. The skills of an Elementalist's spirits are still shown as "Fire Spirit skill".
- **Real icons.** Follow-up skills and the Brawler's Rampage forms show their own icon instead of the first skill's, and theostones have one at last.
- **Tidier buff lists in Fight details:** effects the game sends only as a number are folded under "N without a name". Healing potions and spirit effects have a name.
- **Casts in Fight details:** an effect that triggers by itself (a theostone, a passive, Phantom) shows "—" instead of a count of its hits, and no longer adds to your total casts.
- **To help find what is left:** with Game FPS on, `meter.log` notes each long frame of the game and what the meter did just before it.
