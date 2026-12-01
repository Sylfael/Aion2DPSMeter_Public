# Aion2DPSMeter 0.26.0

# Aion2DPSMeter 0.26.0

A fixes release, after an outside review of the code, plus a cleaner Party window. Nothing new to learn. Like every release, it has not run on Windows before you get it.

- **Party window, easier to read in the 20 seconds you have.** The gear column stays visible at the default size. Each row's chips say why someone is flagged first. The whole row opens its card, and Esc closes it. The expanded card puts what you saw with that player first. Errors no longer get cut off. The countdown reads at a glance.
- **Forced-crit checks now use our own data.** The "forced crit not met" lines and the default tracked skills come from the game's own skill texts and our own recordings. The two "skill level 20" rules are gone (our recordings show the Specialty is what matters), and so are two lines we could not confirm.
- **Fixes you might notice:**
  - The Teach-a-menu preview and zoom were blank in real builds. They show again.
  - With "only in combat" on, the status bar stayed visible but could not be clicked. It can now.
  - A version that the update watcher rolled back can be tried again (Settings → About → Try again).
  - Starting the meter in the middle of a session no longer duplicates items in the Gear and Wealth windows when you move or enchant something.
  - If a party member is swapped mid-fight, the Buffs tab no longer gives up.
  - "Hide names" also hides names in ticket alerts and the armory id in the gear export.
  - The screen copy no longer grabs other windows while the game is not in front.
  - Network capture is steadier when the game opens or closes connections during a fight.
- **Under the hood:** safer handling of bad network answers, a few memory bounds, and a stricter release check.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
