# Test RC7 rotation in three minutes

[Français](Verifier-la-rotation-RC7) · [Getting started](Getting-started)

1. Open **File → Settings**. Choose individual idling and set **Switch after unchanged drops (min)** to **3**. Select **Accept**. The default is **120 minutes** and the setting persists after restart.
2. Run the automatic queue with at least two eligible games. Note the active title, its AppID and its positive remaining count. Timing starts at the first successful check while its helper is ready. Leave the PC awake and the queue running.
3. When a successful check confirms the same count after at least three minutes, look for a different active title. Open **Diagnostics** and find the first title and AppID. For four cards, an example message is “Card drops remaining: 4, unchanged for 0 h 3 min. Moving to the next game.” The displayed hours and minutes reflect elapsed time and may exceed the setting.
4. If the count changes, the queue pauses or a read fails, the observation restarts. With only one eligible game, Diagnostics reports the duration and the game stays active. The manual **Test a game** tool does not run this queue test.
5. To restore the usual delay, set the value back to **120** and select **Accept**.
