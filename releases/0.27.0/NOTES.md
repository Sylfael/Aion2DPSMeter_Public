# Aion2DPSMeter 0.27.0

# Aion2DPSMeter 0.27.0

New panels you can place anywhere, a smarter Gear window, and quicker links to other players. All of it is new code that has not run on Windows before you get it.

- **Panels you can place.** Settings → Overlays. Each panel is its own small window. Press **Ctrl+Shift+P** (or use the button in Settings or the tray) to move and size them, and press it again when done. Outside that mode the panels never take a click, so they never get in the way of the game. They hide with the meter and over game menus. Each panel you turn on uses some memory, so only turn on the ones you want.
  - **Target card: Off / Toast / Popup.** Toast shows the card with the alerts as before. Popup puts it in its own panel. Either way, the card now stays 10 s, dimmed, after your target is gone, so you can read it after the fight.
  - **World timers.** Pin field bosses and events with ★ in Tracker → World. The bar shows the time left (HH:MM:SS) or the spawn time (HH:MM). Field-boss times come from the last time you opened the world map; nothing is guessed.
  - **Your buffs.** Choose the buffs to watch (Power of the Storm, Experienced Counterstrike, …) and see how long each has left.
  - **Party recasts.** Choose skills per class. When a party member casts one, a bar shows when it should be back, from the cooldown the game sends. It is the expected time: cooldown reductions (procs, Power of the Storm, god stats, titles, wings) can bring it back sooner, and a new cast simply restarts the bar.
- **Gear window: which rolls are good.** Every soul-binding line is marked Keep, Either or Replace, the way aion2-tools now judges them from the Global top players. The advice never tells you to reroll a line your build uses, or a line that holds a Specialty level (your skill levels are read from the armory when you link it). "Also keep for" protects lines your other builds use. Gear scores move a little with the new data.
- **Click a name for Gear or Logs.** In the Party window, the Targets tab, and on the overlay's rows (right-click), a player's name opens a small menu: **Gear** opens their aion2index page, **Logs** their abysslogs page, in your browser. The meter itself fetches nothing from those sites.
- **Fewer "checking" moments after a patch.** The game builds seen so far ship as verified, so a new install on them starts verified.
- **Steadier numbers in rare cases:** a boss that leaves view for a moment keeps its fight, capture gaps are judged by how long data is really missing, and a closed connection is cleaned up properly.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
