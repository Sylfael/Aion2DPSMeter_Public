# Aion2DPSMeter 0.25.0

# Aion2DPSMeter 0.25.0

Two new things, both new code that has not run on Windows yet: a card for the enemy player you target, and what your items are worth on the Exchange. No change to any damage number.

- **Target card (off by default).** Turn it on in Settings → Alerts → Target card. When you Tab or click onto an enemy player (in the Abyss, a player of the other race counts as an enemy from the first Tab), a small card on top of the alerts shows their class, name, server, Abyss rank, combat power and HP. The gear score shows "—" until you inspect them in game. A third line counts kills both ways, how often you targeted them and when you inspected them. Targeting someone sends nothing anywhere.
- **Targets tab.** The Party window lists the last 20 players you targeted, for this session only (nothing is saved). Each row can be looked up on the armory (only when you click Look up), or opened on abysslogs, AionFlex or in the Gear window after an inspect. ✕ forgets a row; "Clear list" can be undone for 5 seconds.
- **Wealth tab (Tracker).** Your bag, warehouse and Kinah priced against the Exchange, item by item, with a net-worth line over time. Prices come from aion2.exchange, a community price site, once an hour (only the server is sent, never what you hold); you can turn that off in ⚙ Wealth. Prices are community data and can be out of date.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
