# Aion2DPSMeter 0.39.1

# Aion2DPSMeter 0.39.1

Class overlay: timers that match the game, and fewer redraws. Like every release, it has not run on Windows before you get it.

- **Cooldowns follow the game.** The Class overlay used to count down the cooldown a skill started with, whatever happened next. It now follows the changes the server sends for your own skills: cuts (Typhoon Flurry on Exploding Fist and Ascending Blow), full resets, and charges coming back. Your own row in Party recasts follows them too. Other players' cooldowns are not sent to you, so their rows stay an estimate.
- **Micro stutters: a likely cause reduced.** While a buff or a cooldown was running, the Class overlay redrew itself on every frame of your monitor, on top of the game. It now redraws about 32 times a second in our test, down from 60 on a 60 Hz screen; faster screens should gain more. Bars and sweeps move in small steps, so they look slightly less smooth. We could not measure this in the game: if you still feel stutters when you press a buff, turn the Class overlay off for a moment and tell us whether they stop.
- **Correction to the 0.39.0 notes:** the Season 2 buff change moves rDPS and nDPS by usually less than 0.3 %, slightly more in a very short fight.
- If something looks wrong, please send `meter.log` (it never holds other players' names).
