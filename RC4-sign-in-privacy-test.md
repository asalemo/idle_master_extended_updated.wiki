# Verify both RC4 sign-in methods after closing the app

[Français](Verifier-la-confidentialite-RC4) · [Getting started](Getting-started)

Run this test on your own PC. Keep your password, Steam Guard codes and cookies on your device. To report a result, give the step name and “passed”, “failed” or “not tested”.

## Set a preference you can check

Extract the entire RC4 Windows x64 ZIP into a new, empty folder. Open the Steam desktop client, then run `IdleMasterExtended.exe`. In **File → Settings → Interface Language**, explicitly select **English** and click **Accept**. Remember this choice for the restart check. If prompted to restart, do so before testing.

## Test 1 — Sign in with Steam

1. Select **Sign In → Sign in with Steam**. On Steam’s official page, sign in and complete Steam Guard if prompted. Select **Use this Steam account** and check that Idle Master shows a successful connection.
2. Quit Idle Master **without selecting Sign Out**. If the window minimizes to the notification area, quit the app there as well. In Task Manager, check that `IdleMasterExtended.exe` has exited. You can leave Steam running.
3. Before reopening Idle Master, wait about 15 seconds. In File Explorer, open `%TEMP%` and look for `IdleMasterExtended-WebView2-*`. Compare folder timestamps with your test time. After a normal exit, the temporary folder for this run should disappear. A forced shutdown can leave temporary files behind.
4. Reopen Idle Master. You should see **Sign In** again, and **English** should still be explicitly selected in Settings.

## Test 2 — Enter session details manually

1. Open **Sign In → Enter session details manually**. Check that the fields are empty. Enter your own Steam Community `sessionid` and `steamLoginSecure`. The parental cookie is optional. Select **Update** and wait for confirmation. If you used the clipboard, clear the copied values, including **Windows + V** if clipboard history is enabled.
2. Quit Idle Master completely without signing out, as in the first test. Reopen it. Check that **Sign In** is offered again, the manual fields are empty and your language preference was retained. You can close the form without entering anything.

## Check Diagnostics and report your result

Check the extraction folder for a newly created `error.log`. None should appear. If **Diagnostics** displayed an incident during a test, check that its entry is gone after restart. There is no need to trigger an error. The Steam desktop client can stay signed in independently. These checks cover Idle Master and its temporary WebView2 profile. Windows and Steam manage their own data.

Example report: “RC4, Windows 11. Browser sign-in passed. Manual sign-in passed. Both required sign-in again. Fields empty, language retained, no new log.” If a check fails, give the step and what you observed. Leave out credentials, screenshots of the form and configuration files.
