# Aion2DPSMeter 0.37.0

# Aion2DPSMeter 0.37.0

A polish pass over the meter and Fight details, and one look across every window. Like every release, it has not run on Windows before you get it.

- **Meter overlay.** The end of a fight now shows how it ended right after the timer (KILL in green, a reset or despawn in red) and, for a frenzy you beat, "3:37 before frenzy". The header facts are separated by dots. The doubt mark no longer moves the party number. Death tags shrink to a dot only when a name really needs the room. The More panel uses the same switches and rows as Settings, with Windows, Actions and Quick settings headings. The footer buttons still step back in combat, but the Party count and the update dot stay readable. The status bar no longer cuts its text.
- **Fight details.** The tabs stay at the top while you scroll and never move between tabs. The header keeps the fight on one line and its numbers on up to two, the healing totals moved next to the healing chart, the player list shows two and a half rows (scroll for more), and stat tiles have a clear edge. Records rows work with the keyboard.
- **Every window looks like one product.** Party, Fight details, Tracker and Gear share the same tabs (with Text size on the right), cards, switches, checkboxes, menus, icon buttons and empty-page messages as the new Settings window. Custom light themes now keep their borders, checkboxes and readable item-grade colours.
- **Fixed:** the Party badge in the footer counted expired applications and your own; it now matches the list. Clicking the × on an alert toast opened a window instead of closing the toast; it now only closes it.
- **Lighter Class overlay.** It redraws once a second while its timers are above 10 s (ten times a second only for the last 10 s, where it shows tenths), and stops animating while it is hidden.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
