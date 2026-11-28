# Read an error in Diagnostics

[Fran�ais](Lire-les-erreurs-dans-Diagnostics)

In Windows RC7, a helper failure appears in the **Diagnostics** menu in the main window. The menu becomes visible after the first recorded problem. If the single-game test shows **Diagnostics**, close the test window first so you can use the main menu.

1. Open **Diagnostics** and select the entry for the affected title. Game entries show the most recent occurrence time, game name, AppID, reason and **Attempts**. Application-wide errors can appear without a game name.
2. Read the reason. Repeated failures for the same AppID and reason update one entry and move it to the top. The number beside **Diagnostics** counts distinct problems. The menu keeps up to 50 for the current application session.
3. Choose **Copy details** to copy the entry. If reporting an issue, include the release tag, Windows version and whether you used the single-game test or the automatic queue. Omit cookies and other sign-in values. [Report an issue](https://github.com/asalemo/idle_master_extended_updated/issues)

| If the entry says… | What to do |
| --- | --- |
| Steam initialization failed | Open the desktop Steam client, sign in, and check that the signed-in account can access the selected game. |
| The native Steam library could not be loaded | Extract the complete RC7 Windows x64 ZIP into a fresh folder. Keep the DLLs beside the executables. |
| Could not start steam-idle.exe | Check that the helper is beside IdleMasterExtended.exe. The rest of the entry gives the Windows launch error. |
| The helper stopped unexpectedly, or an exit code is shown | Copy the entry, then test the same title once more. Record whether the same reason recurs. |

## Retry the right game

**During a single-game test**, a failed attempt ends the test. After fixing the cause, open **File → Test a game**, select the same title and click **Test a game**. The queue stays paused. [Single-game walkthrough](Test-a-single-game)

**During automatic idling**, a failed helper waits one minute before its next attempt. The entry’s **Retry now** action is available while that game has a pending retry. **File → Retry now** retries all pending games. Pausing cancels pending helper retries.

A Steam Community outage during startup is a separate condition. The application keeps the current session in memory and tries again after one minute. An explicit expiry response requires signing in again.

Read or copy the details before closing Idle Master. RC7 keeps Diagnostics in memory for the current run.

## Rotation after the configured delay

An entry such as “Card drops remaining: 4, unchanged for 0 h 3 min. Moving to the next game.” records a queue decision. The duration starts with a successful card check and is reported at a later check. With only one eligible game, Diagnostics explains why it stays active. Entries last for the current run.

[Verify the switch to the next game with a three-minute test](Verify-RC7-game-rotation)
