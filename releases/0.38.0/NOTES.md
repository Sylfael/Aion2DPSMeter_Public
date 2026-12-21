# Aion2DPSMeter 0.38.0

# Aion2DPSMeter 0.38.0

The second half of the polish pass: Party window, Gear, Tracker, toasts and panels. Like every release, it has not run on Windows before you get it.

- **Toasts.** Every toast now has the same shape, with a coloured edge and a small icon for its kind (bell for bosses, ticket, armor for gear, trophy for records, people for applicants, paw for pets), so you can tell them apart at a glance mid-fight. Applicant and record toasts keep up to three lines so their numbers stay visible. The record toast is no longer the boss-warning amber.
- **Tracker.** World's columns now line up across every map, boss names stay readable in a small window or with large text, the per-boss "Alert" is a quiet bell button and the lead-time chips are calmer (the chosen ones are bold). Tickets reads more cleanly, and Wealth's "Prices are off" note links to the setting.
- **Gear.** The header keeps your character and armory link on top, and Build, Side and "Also keep for" sit in one toolbar under the tabs, in the same place on every tab. The summary uses labelled tiles, Best next upgrades is one tidy card, and the Keep / Replace / Sync tags read as labels, not buttons. At the smallest window the content shows straight away.
- **Party window.** Targets' "forget" moved next to the other row actions, GS no longer disappears in a narrow window, the name menu opens below the name instead of over the links, and the room line and footer adapt to text size.
- **Panels.** The timer bar's rows are separated and say "+1 more"; placement mode has a larger Done button. On the Class overlay the seconds sit above the charges badge ("1/2") instead of under it.
- **Custom light themes:** states, stars, chips, links and Gear tags are now dark enough to read.
- **Lighter in the background.** The alert sound releases its audio between alerts. The Class overlay now truly stops drawing while it is hidden: in 0.37.0 its cooldown sweeps and gauge bars kept animating behind the scenes; measured, a hidden Class overlay went from 60 frames a second to under 1.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
