# Verify the switch to the next game in RC5

[Français](Verifier-la-rotation-RC5) · [Getting started](Getting-started)

**Expected result.** If a game stays at four remaining cards, for example, for at least two hours of observation, the automatic queue moves to another eligible game. Diagnostics identifies the deferred title, its AppID, the remaining count and the observed duration.

1. **Prepare the queue.** Open RC5, sign in to Steam and Idle Master, and check that at least two games have drops remaining and are eligible under your settings. In **File → Settings**, choose to idle games individually. Use the automatic queue. The **Test a game** window pauses that queue when you start a test.
2. **Note a starting point.** Once the first game is shown as in-game, click its remaining-card count to bring the next check forward. Note the title, remaining count and time of the successful check. With four cards remaining, the countdown normally returns to about 15 minutes. The duration starts with the first successful reading in this series, which may precede your note.
3. **Let the queue run.** Keep the PC awake and the app open. If the count changes, start observing the new value. Pausing, a helper stopping or a failed read also interrupts the observation. After two hours without change, wait for the next successful check or bring it forward by clicking the count again. This requests a reading without advancing the two-hour clock.
4. **Check both results.** Open **Diagnostics** in the main window and find the entry for the first game. Example: “Card drops remaining: 4, unchanged for 2 h 15 min. Moving to the next game.” Check that the duration is at least two hours and that the main window shows a different title after the short transition. The first game remains eligible for a later turn.

**If the game stays active.** With only one eligible game, expect “This is the only eligible game” in Diagnostics with the duration. If a card drops before the threshold, the stalled-game scenario has yet to be tested. Reaching zero remaining cards is a normal completion.

Read Diagnostics before closing the app. To report a discrepancy, give the check times, remaining count, duration shown and whether the title changed. No sign-in details are needed.
