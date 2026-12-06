# Getting started on Windows

## Install and sign in

1. Download the Windows x64 ZIP from the [latest release](https://github.com/asalemo/idle_master_extended_updated/releases/latest) and extract the whole archive.
2. Open the Steam desktop client and sign in. Run `IdleMasterExtended.exe`.
3. Select **Sign In** and choose Steam sign-in or manual session details. To reuse your session, enable **Remember this Steam session on this PC** first. Windows encrypts it for the current Windows user. It is checked at startup and deleted when you sign out.

## Language and queue

Select your language under **File → Settings** and restart Idle Master. Open **File → Game queue** to see which titles are active, waiting or deferred.

Games marked **Private** in Steam are skipped when the privacy check succeeds. Diagnostics names the skipped title and its AppID. Steam awards the cards and the app reads the badge count.

<a name="test-the-rc8-card-counter"></a>
<a name="test-the-rc8-game-queue"></a>
<a name="compare-the-steam-badge-and-verify-automatic-rotation-in-three-minutes"></a>

## Test rotation and the counter

1. Choose a rotation delay of **3 minutes** in Settings and run the solo queue with at least two eligible titles.
2. Compare the active title’s remaining drops to its Steam badge page after Idle Master confirms a read.
3. If the count remains unchanged for three minutes, look for the rotation in Diagnostics. A card drop restarts the observation period. Restore the default **120 minutes** after the test if desired.

Record the active title and AppID, Steam badge count, Idle Master count, time of the last confirmed read and next title.
