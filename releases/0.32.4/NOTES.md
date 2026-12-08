# Aion2DPSMeter 0.32.4

# Aion2DPSMeter 0.32.4

A tidier column picker, a Buff column, and a Wealth total that no longer counts the warehouse twice. Like every release, it has not run on Windows before you get it.

- **Columns, easier to pick.** Settings → Meter → Rows → Columns is now its own block: Minimal / Default / Everything presets, a preview of the overlay's header as you choose, and the columns in two groups (Damage, Healing), one line each. Hover a column for the full explanation.
- **New Buff column:** what a player's buffs added to the others' hits, per second ("+26.6k"); "—" for a player who gave nothing. rDPS is DPS plus this, so players without party buffs have an rDPS equal to their DPS, and the Buff column shows who gave what.
- **Wealth, All characters:** the warehouse is shared by the characters of a server, so it now counts once per server (from the most recent login) instead of once per character. Each character's Kinah, bag and the rest still add up.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
