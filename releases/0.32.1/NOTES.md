# Aion2DPSMeter 0.32.1

# Aion2DPSMeter 0.32.1

The rest of 0.32.0's clean-up. Nothing new to learn; the meter does less work while you play. Like every release, it has not run on Windows before you get it.

- **Saving never holds up the overlay.** The meter's data files (gear, timers, pets, tickets, the people you met, records…) are now written in the background instead of on the thread that feeds the overlay. If a file cannot be written (disk full, a program holding it), the meter keeps trying as before and tells you after a few failures. On quit it finishes the last writes first.
- **Long trash fights are split every 10 minutes** (with "Boss fights only" off). A grind that never paused kept growing one fight for hours; Fight details shows the split as "split (10 min)".
- A little less work per packet while capturing.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
