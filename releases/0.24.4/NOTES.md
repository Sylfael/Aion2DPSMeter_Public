# Aion2DPSMeter 0.24.4

# Aion2DPSMeter 0.24.4

The meter comes back after Win+D, and says so when a window cannot open. No change to any number.

- **The overlay comes back after Win+D.** Win+D (Show Desktop) minimises the overlay. Going back to the game with Alt+Tab or a click used to leave it minimised until a tray click. Now, once the game is in front again, the overlay comes back within a few seconds, at its place and without taking the focus. This also works when it was faded for a game menu. While the desktop is showing, the meter leaves it down.
- **The overlay keeps its place.** "Reset windows (unstick)" and Ctrl+Shift+M bring back a minimised overlay where it was. Before, they moved it to the top-left corner. A minimised overlay's place is no longer saved, so the meter no longer starts at the default place after one.
- **A window that cannot open says so.** Windows' web view sometimes refuses to make new windows (Tracker, Party) while the overlay keeps working. The meter now tries once more another way. If that fails too, it shows one notice: "A window could not open (Windows web view error). Restart the meter to get it back." The Party window no longer retries every few seconds in the background, and "Reset windows (unstick)" names the window that could not open. If you see that notice, please send `meter.log`.
