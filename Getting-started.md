[Français](Premiers-pas)

## Install RC8 on Windows x64

Download the [RC8 Windows ZIP](https://github.com/asalemo/idle_master_extended_updated/releases/download/v1.11.0-rc.8/IdleMasterExtended-1.11.0-rc.8-win-x64.zip) and extract the entire archive to a new folder. Keep `Languages`, `runtimes` and the other files beside `IdleMasterExtended.exe`. Open the Steam desktop client, sign in to the account that owns your games, then run `IdleMasterExtended.exe`.

## Sign in to Steam Community

Select **Sign In** in the main window, then choose either method.

- **Sign in with Steam** opens Steam’s official page in a private WebView2 window. Sign in to the same account as the desktop client, complete Steam Guard if prompted, then select **Use this Steam account**.
- **Enter session details manually** opens the session form. Enter your own `sessionid` and `steamLoginSecure`. The parental cookie is optional. Select **Update** to validate the session. Keep these values out of screenshots and issue reports.

Sign out or close Idle Master to end the session. Preferences such as interface language and game lists persist. Manual session values, activity counters and Diagnostics stay in memory. RC8 does not write an application error log. Browser sign-in requires Microsoft Edge WebView2 Runtime and uses a temporary private profile. The application attempts to remove it at shutdown. A forced exit may leave temporary files. RC8 clears obsolete session values from the active settings; older installations can still contain files they created.

[Verify both sign-in methods and privacy after exit](RC8-sign-in-privacy-test)

## Change the interface language

Open **File → Settings → Interface Language**. Choose a language by its native name, or **Windows language** to follow Windows. Select **Accept** and restart Idle Master. If you were using the private Steam Community session, sign in again after the restart.

## Test one installed game

The test uses the signed-in Steam desktop client and works before you connect Steam Community. Open **File → Test a game**, search by title or exact AppID, select a game and click **Test a game**. Look for **Steam confirmed in … s**, then click **Stop test**. Starting the test pauses the automatic queue. Select **Resume Idling** in the main window when you want to resume it. [Full test instructions](Test-a-single-game) · [Diagnostics and recovery](Diagnostics-and-recovery)

## Choose a mode

Use **File → Settings**. Choose single-game idling to keep one title active at a time. Fast mode groups eligible titles below two recorded hours, up to 30 helpers at once. It checks the group every five minutes. When one qualifies for solo use or only one remains, it keeps that helper active. Steam controls card availability and timing.

Pause before switching accounts or starting another session of the application.

## When a game stops dropping cards

In the automatic queue, a solo game moves aside at the first successful check at least the configured delay (120 minutes by default) after its positive remaining count was first observed unchanged. A changed count, failed read or pause restarts the observation. The game stays eligible for another turn. Open **Diagnostics** for the title, AppID, remaining count and elapsed hours and minutes. If there is no other eligible game, it stays active. This rule applies to automatic solo idling, not the manual single-game test.

[Verify the switch to the next game with a three-minute test](Verify-RC8-game-rotation)

## Test the RC8 card counter

Extract RC8 to a new folder and launch it with Steam running. In File → Settings, use 120 minutes if you previously set a three-minute rotation. In the automatic queue, note the active title and its remaining drops. Open the badge for the same game in Steam Community and compare its remaining drops with Idle Master. Click the remaining count in Idle Master to request another check.

For an already tracked game, an absent or unreadable counter should preserve the last known number. A failed single-game counter read schedules another check in about a minute. A confirmed zero lets the queue advance. An unchanged positive count can still trigger the configured rotation delay. Steam controls actual card awards. If the counters disagree, report the two numbers, the title and whether Steam shows you in-game. Keep session details private.

## Test the RC8 game queue

1. Extract the entire Windows ZIP into a new folder. Sign in and open **File → Settings**. Choose individual idling, default sorting and **3** for **Switch after unchanged drops (min)**. Use the automatic queue with at least two eligible games.
2. Note the active title, remaining count and last confirmed read. Compare the count with the same game’s Steam badge. Click the count to request another read. A successful check updates its time. If a read fails, look for the failure time and retry countdown. Do not disconnect intentionally.
3. Open **File → Game queue**. Check active, waiting and deferred titles and the session totals. Select a waiting title and choose **Move to front**. Verify it becomes active after the transition. Choose **Skip now** and verify the current title moves aside.
4. For the active solo game, choose **Keep this game active**. Check that the main window indicates suspended rotation. Choose **Resume rotation** for the timed test. At a successful check after three minutes at the same positive count, verify that another title starts. In **Diagnostics**, check the previous AppID, count and elapsed time. A changed count, failed read or pause restarts observation. With only one eligible title the game stays active.
5. Compare the session totals before and after a queue change. Moving a title alone should not add a drop. A confirmed decrease counts per game. On a large library with default sorting, an eligible helper can start before all badge pages finish loading. Restore **120 minutes** after the test if desired.

### Compare the Steam badge and verify automatic rotation in three minutes

1. Sign in to Idle Master and the Steam desktop client with the same account. In **File → Settings**, select individual idling, set the delay to **3 minutes**, then select **Accept**. In **File → Game queue**, check that another eligible title is waiting. Select **Resume rotation** if it appears.
2. Note the active title and open its badge from [My Steam badges](https://steamcommunity.com/my/badges/). Record the number of **card drops remaining**. Click the count in Idle Master. Wait for the last confirmed read time to update, then record the RC8 count. Matching values pass the comparison.
3. Let the automatic queue run and watch **Unchanged**. The observation may have started before you clicked. A count decrease, a pause or a failed read resets the timer. Leave the manual queue controls alone during this observation.
4. At the first successful read after at least three minutes at the same positive count, check that another title becomes active. In **Diagnostics**, find the previous title and AppID and record the duration. For example: “Card drops remaining: 4, unchanged for 0 h 3 min. Moving to the next game.” If the title stays active, record the displayed status (only eligible game, rotation suspended or read failed). Once the delay has elapsed, you can click the count to request another read.

**Copyable result template**

`Steam badge: __ | RC8 after confirmed read: __ | Duration in Diagnostics: __ | Next game: yes/no`

If there is no entry, write “no entry” in the duration field. No credentials or cookies are needed. After testing, you can restore **120 minutes**.
