[Français](Premiers-pas)

## Install RC3 on Windows x64

Download the [RC3 Windows ZIP](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.3/IdleMasterExtended-1.11.0-rc.3-win-x64.zip) and extract the entire archive to a new folder. Keep `Languages`, `runtimes` and the other files beside `IdleMasterExtended.exe`. Open the Steam desktop client, sign in to the account that owns your games, then run `IdleMasterExtended.exe`.

## Sign in to Steam Community

1. In the main window, select **Sign In**. Steam’s sign-in page opens in a private Microsoft Edge WebView2 window.
2. Sign in to the same account and complete Steam Guard if prompted.
3. Select **Use this Steam account**. The app detects your public SteamID and returns to the main window. You don’t need to find your SteamID or copy cookies.

This connection lets the automatic queue read your Steam badges. Selecting **Sign Out** or quitting Idle Master ends the private session. If the sign-in page cannot open, check that the Microsoft Edge WebView2 Runtime is installed.

## Change the interface language

Open **File → Settings → Interface Language**. Choose a language by its native name, or **Windows language** to follow Windows. Select **Accept** and restart Idle Master. If you were using the private Steam Community session, sign in again after the restart.

## Test one installed game

The test uses the signed-in Steam desktop client and works before you connect Steam Community. Open **File → Test a game**, search by title or exact AppID, select a game and click **Test a game**. Look for **Steam confirmed in … s**, then click **Stop test**. Starting the test pauses the automatic queue. Select **Resume Idling** in the main window when you want to resume it. [Full test instructions](Test-a-single-game) · [Diagnostics and recovery](Diagnostics-and-recovery)

## Choose a mode

Use **File → Settings**. Choose single-game idling to keep one title active at a time. Fast mode groups eligible titles below two recorded hours, up to 30 helpers at once. It checks the group every five minutes. When one qualifies for solo use or only one remains, it keeps that helper active. Steam controls card availability and timing.

Pause before switching accounts or starting another session of the application.
