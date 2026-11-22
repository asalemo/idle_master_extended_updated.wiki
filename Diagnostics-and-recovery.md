## Read the status

**Starting** means the helper is launching. **Currently in-game** means the helper confirmed that its local Steam API initialization succeeded. The public profile and card-drop counter can update separately.

After an unexpected exit, open **Diagnostics**. Entries show the time, game, AppID and available reason. The menu keeps the most recent 50 events of the session. Pause and normal game switches do not create failure entries.

| Message | What to check |
| --- | --- |
| Steam initialization failed | Open the desktop Steam client, sign in and verify the account can access that game. |
| Steam library could not be loaded | Re-extract the complete Windows x64 package into one directory. |
| Could not start steam-idle.exe | Verify the helper is present beside the main executable. The message includes the Windows launch error. |
| Helper closed or unexpected exit code | Note the game, AppID, time and code, and whether other games continue. |

## Retry

Failed games wait one minute before another automatic attempt. Use **File → Retry now** after correcting the problem. Pause stops pending helper retries. If Steam Community cannot verify the saved session on startup, the app keeps the saved values and checks again after a minute. An explicit expiry response asks you to sign in again.

When [reporting a problem](https://github.com/asalemo/idle_master_extended_updated/issues), include the release tag, Windows version, mode and diagnostic text. Remove account identifiers and authentication values from any attachments.
