[Français](Premiers-pas)

## Install RC6 on Windows x64

Download the [RC6 Windows ZIP](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.6/IdleMasterExtended-1.11.0-rc.6-win-x64.zip) and extract the entire archive to a new folder. Keep `Languages`, `runtimes` and the other files beside `IdleMasterExtended.exe`. Open the Steam desktop client, sign in to the account that owns your games, then run `IdleMasterExtended.exe`.

## Sign in to Steam Community

Select **Sign In** in the main window, then choose either method.

- **Sign in with Steam** opens Steam’s official page in a private WebView2 window. Sign in to the same account as the desktop client, complete Steam Guard if prompted, then select **Use this Steam account**.
- **Enter session details manually** opens the session form. Enter your own `sessionid` and `steamLoginSecure`. The parental cookie is optional. Select **Update** to validate the session. Keep these values out of screenshots and issue reports.

Sign out or close Idle Master to end the session. Preferences such as interface language and game lists persist. Manual session values, activity counters and Diagnostics stay in memory. RC6 does not write an application error log. Browser sign-in requires Microsoft Edge WebView2 Runtime and uses a temporary private profile. The application attempts to remove it at shutdown. A forced exit may leave temporary files. RC6 clears obsolete session values from the active settings; older installations can still contain files they created.

[Verify both sign-in methods and privacy after exit](RC6-sign-in-privacy-test)

## Change the interface language

Open **File → Settings → Interface Language**. Choose a language by its native name, or **Windows language** to follow Windows. Select **Accept** and restart Idle Master. If you were using the private Steam Community session, sign in again after the restart.

## Test one installed game

The test uses the signed-in Steam desktop client and works before you connect Steam Community. Open **File → Test a game**, search by title or exact AppID, select a game and click **Test a game**. Look for **Steam confirmed in … s**, then click **Stop test**. Starting the test pauses the automatic queue. Select **Resume Idling** in the main window when you want to resume it. [Full test instructions](Test-a-single-game) · [Diagnostics and recovery](Diagnostics-and-recovery)

## Choose a mode

Use **File → Settings**. Choose single-game idling to keep one title active at a time. Fast mode groups eligible titles below two recorded hours, up to 30 helpers at once. It checks the group every five minutes. When one qualifies for solo use or only one remains, it keeps that helper active. Steam controls card availability and timing.

Pause before switching accounts or starting another session of the application.

## When a game stops dropping cards

In the automatic queue, a solo game moves aside at the first successful check at least the configured delay (120 minutes by default) after its positive remaining count was first observed unchanged. A changed count, failed read or pause restarts the observation. The game stays eligible for another turn. Open **Diagnostics** for the title, AppID, remaining count and elapsed hours and minutes. If there is no other eligible game, it stays active. This rule applies to automatic solo idling, not the manual single-game test.

[Verify the switch to the next game with a three-minute test](Verify-RC6-game-rotation)
