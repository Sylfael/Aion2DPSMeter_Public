# Aion2DPSMeter 0.32.0

# Aion2DPSMeter 0.32.0

A clean-up release: a review of the whole app, and every fix it called for. Little looks different; the meter is lighter, safer and more private. Like every release, it has not run on Windows before you get it.

- **Lighter while you play.** In a party the overlay no longer redraws for every member's full card several times a second, each window loads only its own code, Fight details stops re-reading a fight that has ended, and the meter writes its data files less often (using a potion no longer rewrites your gear file).
- **Fewer lost hits when your PC is busy.** A short stall no longer makes the meter give up on packets that were only late. With ExitLag or another accelerator, your browser's traffic is no longer read while the game connects directly.
- **Fixed: a crash** that stopped the meter from finding the game when a running program had a name with non-Latin characters.
- **Fixed: a character name in `meter.log`** (ticket alerts wrote it). The log never holds names.
- **Anonymize names (`--anonymize`) hides more.** The short `#abc123` tags can no longer be turned back into names, and the aion2-tools and abysslogs links (which hold the real name) are hidden.
- **Party window:** a new applicant's look-up no longer waits behind "+ranks" counts; after the armory or abysslogs says "too many requests", the meter pauses instead of asking again. Imported memo files are held to the memo limits.
- A garbled packet can no longer put an impossible hit into a fight or your records.
- The download is smaller.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
