# Test a single game on Windows

[Fran�ais](Tester-un-seul-jeu)

Use this RC6 test to check whether the desktop Steam client recognizes one installed title. You can run it before setting up Steam Community sign-in for the automatic card queue.

1. Open Steam on Windows and sign in to the account that owns the game. Extract the complete [RC6 Windows x64 ZIP](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.6/IdleMasterExtended-1.11.0-rc.6-win-x64.zip) and open **IdleMasterExtended.exe**.
2. Choose **File → Test a game**. When **Reading Steam libraries…** finishes, type part of the title or its exact numeric AppID. The list comes from installed titles on accessible Steam library drives. If a title is missing, check its installation and library drive in Steam.
3. Select the title and click **Test a game**. This pauses the automatic queue and starts one helper. The status first shows **Starting…**.
4. Look for **Steam confirmed in … s**, alongside the game name and AppID. This means the helper initialized its local Steam session. To check the activity other people might see, look at the game title in Steam’s Friends list. Card drops have their own timing.
5. Click **Stop test** and check for **Stopped**. Closing the test window also stops its helper. The queue stays paused until you choose **Resume Idling** in the main window.

If the test shows the game name followed by **Diagnostics**, the helper has stopped. Close the test window, then open **Diagnostics** in the main window to read the reason. After fixing the problem, return to **File → Test a game** and start a fresh test. [Read the diagnostic messages](Diagnostics-and-recovery)
