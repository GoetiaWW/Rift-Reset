# Rift Reset

**By Dev.Goetia**  ·  Windows 10 and 11  ·  Version 1.3.0

**[Download Rift Reset for Windows](https://github.com/GoetiaWW/Rift-Reset/releases/download/v1.3.0/Rift-Reset-1.3.0-Windows.zip)** · [Offline guide](https://github.com/GoetiaWW/Rift-Reset/releases/download/v1.3.0/Rift-Reset-Guide.txt) · [All releases](https://github.com/GoetiaWW/Rift-Reset/releases)

League of Legends won’t reopen after a Vanguard error? **Close all** automatically finds and closes the selected League and Riot Client processes in one click. You can skip the manual steps in Task Manager. Rift Reset leaves Riot Vanguard alone. Reopen League yourself when you’re ready.

[After a Vanguard error](#after-a-vanguard-error) · [Download and install](#download-and-install) · [Choose apps](#choose-apps) · [Troubleshooting](#troubleshooting)

> [!WARNING]
> **Save your work first.** Close all force-closes every selected app immediately, including hidden selections. It can end a match, interrupt an update or discard unsaved work. Wait until you’re out of the match and updates have finished.

## After a Vanguard error

Write down the full **VAN code** before closing anything. Check [Riot Games’ Vanguard error guide](https://support.riotgames.com/en-us/riot/performance/vanguard-error-codes) for that exact code.

For **[VAN 59](https://support.riotgames.com/en-us/riot/performance/error-van-59)**, Riot recommends restarting Riot Client first. If the client is stuck or still running in the background, use these steps.

1. [Download and open Rift Reset](#download-and-install). Choose the screen where you want the window.
2. Click the **down arrow** if the icons are hidden. Keep **League** and **Riot Client** on the list. Use the **+** button to restore either one if it’s missing.
3. Hover over any app you want to leave running and click the white **×** beside it. For a League and Riot reset, the list should show just **League** and **Riot Client**.
4. Click **Close all** once. Wait for **All selected apps closed** or **Selected apps are already closed**.
5. A green circle fills the button and a white check confirms that the selected processes are closed. The button automatically turns gold again in about 2½ seconds. Click the check to dismiss it sooner. It also clears if a selected app starts again or you edit the list. Open **Riot Client** yourself, then launch **League of Legends**. Reopen any companion apps you need.

**If the error comes back**, follow the remaining steps for your code in Riot’s guide. [Contact Riot Support](https://support.riotgames.com/en-us/riot/tickets/submit) if it persists or isn’t listed.

**Vanguard excluded** means Rift Reset skips Vanguard. It does not tell you whether Vanguard is working. Rift Reset cannot repair Vanguard, change Windows security settings or replace a required PC restart. For example, [VAN 57](https://support.riotgames.com/en-us/riot/performance/error-van-57) has different startup and restart instructions.

## Download and install

You need Windows 10 or 11 with .NET Framework 4.8 or later.

1. [Download the Windows ZIP](https://github.com/GoetiaWW/Rift-Reset/releases/download/v1.3.0/Rift-Reset-1.3.0-Windows.zip). On the [release page](https://github.com/GoetiaWW/Rift-Reset/releases/tag/v1.3.0), expand **Assets** and select **Rift-Reset-1.3.0-Windows.zip**. GitHub’s automatic **Source code** archives do not contain the app.
2. Open **Downloads** in File Explorer. [Check the ZIP](#verify-your-download) before running anything. The app and installer are unsigned, so Windows may show a warning.
3. Right-click the ZIP, select **Extract All**, then **Extract**. Open the extracted folder.
4. Choose **one** way to run Rift Reset.

| File | When to use it |
| --- | --- |
| **Rift Reset.exe** | Double-click for portable use. Keep the EXE in a permanent folder if you pin it to your taskbar. |
| **Rift Reset Setup.msi** | Double-click to install for your Windows account. Open **Rift Reset** from the desktop or Start menu afterward. |
| **Read me.txt** | Open the full offline guide in any text editor. |

Both versions have the same features and share your saved list on this Windows account. Opening Rift Reset leaves your games and apps running until you press **Close all**.

## Choose apps

| 1. Choose a screen | 2. Review the list |
| --- | --- |
| ![Monitor chooser with Left, Main and Right screens](./Monitor%20selection.png) | ![Rift Reset with five selected apps and the Close all button](./Rift%20Reset.png) |

<details>
<summary>Watch the new controls in action</summary>

![Rift Reset showing a hover-only remove control, the compact count, and the green confirmation returning to gold](./Rift%20Reset%20preview.gif)

This preview uses test apps. Long pauses have been shortened.

</details>

Only one Rift Reset window stays open per Windows session. Opening the installed or portable app again brings back the same window.

The monitor chooser appears on the screen with your pointer each time you open or restore the app. Click the monitor you want, even if you only have one. Minimize and restore to choose again. Rift Reset stays on top of other apps and steps behind League when the game or League client has focus.

**Resize the window** by moving your pointer over the title bar. Drag the gold slider left or right to preview the percentage. Release it to resize smoothly. The slider snaps to **75%, 100%, 125%, 150%, 175% and 200%**. Your screen space limits the largest available size. Scroll over the slider to move one step at a time. Click the percentage to return to 100%. The app remembers your choice.

The default list includes **League of Legends** (including PBE), **Riot Client**, **Blitz**, **Porofessor Standalone** and **Archon App**. Closing the shared Riot Client may interrupt launcher features for other Riot games.

| Control | What it does |
| --- | --- |
| **+** | Restore a removed default or pick an open desktop app. Use **Browse…** to choose a local `.exe`. Click the **left arrow** or press **Esc** to cancel. |
| **× beside an icon** | Hover over an app or tab to its remove control. Click the white × to remove it from the list. The app keeps running. |
| **Up / down arrow** | Hide or show the app icons. Hidden apps stay selected. The lower panel slides down before the icons pop into view one by one. Scroll to see additional rows. |
| **Close all** | The power symbol rotates while Rift Reset checks for remaining processes. It force-closes the selected processes in your current Windows session. For a custom EXE this includes every running copy at that exact path. Nothing relaunches automatically. |
| **– / × in the title bar** | Minimize or exit Rift Reset. Neither button triggers a reset. |

When icons are hidden, the **app** count between the arrows shows how many apps will be targeted. The number under the button counts running processes. One app can have several processes.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| **No apps selected** | Click the **+** button to add at least one entry. The button stays disabled while the list is empty. |
| **Selected apps are already closed** | Check that the intended app is listed. If it is, open it normally and try again. |
| **Ignoring a match in an unexpected folder** | A process name matched, but its folder didn’t. Rift Reset skipped it. Check the installation location before closing it manually. |
| **Some processes could not be verified** or **Some may still be open** | Close the remaining app normally and check Task Manager. If you verified the download and an app running as administrator is still open, right-click Rift Reset and choose **Run as administrator**. Leave Vanguard alone. |
| **A custom app stopped closing after an update** | Remove its old icon and use **Browse…** to add the new EXE path. |
| **This executable cannot be added** | Select the actual desktop app. Vanguard, Windows components and some shared processes are excluded. |
| **The download contains no EXE** | Return to **Assets** and choose the Windows ZIP. Extract it before opening the app. |

## Verify your download

In File Explorer, open the folder containing the downloaded ZIP. Click the address bar, type `powershell` and press **Enter**. Run this command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Rift-Reset-1.3.0-Windows.zip" | Format-List Hash
```

Compare the full hash with the value below. Uppercase and lowercase letters are equivalent. If the values differ, do not run the files. Download a fresh copy from the [official release](https://github.com/GoetiaWW/Rift-Reset/releases/tag/v1.3.0).

```text
b809d77f3a579f7d3be4d6b5f05d64d249f0efd05b69acd168d95a59bf40947e
```

## Settings, updates and removal

- **Saved choices** stay on this PC in `%LOCALAPPDATA%\Dev.Goetia\Rift Reset\apps.txt`. The file is created when you change the list. The window size is saved separately in `apps.size` in the same folder.
- **Restore the original five apps** by exiting Rift Reset, opening `%LOCALAPPDATA%\Dev.Goetia\Rift Reset` in File Explorer and renaming `apps.txt` to `apps-old.txt`. Open Rift Reset again. If the file is missing, the default list is already in use.
- **Update** by closing Rift Reset, downloading the [latest release](https://github.com/GoetiaWW/Rift-Reset/releases/latest) and extracting it. Run the new MSI for an installed copy or replace the portable EXE in its original folder.
- **Uninstall** an installed copy from **Windows Settings → Apps → Installed apps** or **Apps & features**. For a portable copy, close it and delete its extracted files. Your saved list and window size remain unless you remove those files separately.

---

**By Dev.Goetia** · Independent Windows utility. Rift Reset is unaffiliated with Riot Games.
