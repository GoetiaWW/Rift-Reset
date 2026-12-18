<p align="center">
  <a name="rift-reset"></a>
  <picture><source
    media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/Rift-Reset/main/assets/rift-title-mobile.webp"><source
    media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/Rift-Reset/main/assets/rift-title.webp"><source
    media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/Rift-Reset/main/assets/rift-title-mobile.png"><img
    src="./assets/rift-title.png" width="52%" alt="Rift Reset — By Dev.Goetia"></picture><picture><source
    media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/Rift-Reset/main/assets/rift-knot-mobile.webp"><source
    media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/Rift-Reset/main/assets/rift-knot.webp"><source
    media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/Rift-Reset/main/assets/rift-knot-mobile.png"><img
    src="./assets/rift-knot.png" width="48%" alt=""></picture>
</p>

<p align="center">
  <strong>Start or restart League of Legends through Riot Client.</strong><br>
  Close selected apps in one click. Rift Reset leaves Vanguard alone.
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9PNW2PQ22M0P"><img width="252" src="./assets/microsoft-store.png" alt="Get Rift Reset from Microsoft Store"></a>
  <a href="https://github.com/GoetiaWW/Rift-Reset/releases/download/v1.4.0/Rift-Reset-1.4.0-Windows.zip"><img width="252" src="./assets/github-download.png" alt="Download the Rift Reset Windows ZIP from GitHub"></a>
  <br>
  Windows 10 &amp; 11 &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset/releases/tag/v1.4.0">GitHub v1.4.0</a>
</p>

<p align="center">
  <a href="#download-and-install">Setup</a> ·
  <a href="#start-or-restart-league">Start or restart</a> ·
  <a href="#after-a-vanguard-error">VAN&nbsp;errors</a> ·
  <a href="https://github.com/GoetiaWW/Rift-Reset/releases/download/v1.4.0/Rift-Reset-Guide.txt">Offline&nbsp;guide</a>
</p>

<p align="center">
  <img src="./Rift%20Reset%20preview.gif" width="392" alt="Rift Reset with Start League and Restart League. Hover to reveal ×, hide the app icons and watch Close all turn green. Demo uses test apps.">
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="280">
</p>

## Download and install

Rift Reset runs on Windows 10 and 11 with .NET Framework 4.8 or later. Choose one download.

### Microsoft Store

Open [Rift Reset in Microsoft Store](https://apps.microsoft.com/detail/9PNW2PQ22M0P), select **Download** and follow the prompts. Launch **Rift Reset** from Start. The Store version supports x64 PCs running Windows 10 (build 19041 or later) or Windows 11.

**Start League** and **Restart League** require v1.4.0 or later. If the Store still offers v1.3.0, use the GitHub ZIP below for these buttons or wait for the Store update.

### GitHub ZIP

Use the ZIP for a portable copy, an MSI installer and an offline guide.

1. **[Download the Windows ZIP](https://github.com/GoetiaWW/Rift-Reset/releases/download/v1.4.0/Rift-Reset-1.4.0-Windows.zip).** If you’re on the [release page](https://github.com/GoetiaWW/Rift-Reset/releases/tag/v1.4.0), open **Assets** and choose **Rift-Reset-1.4.0-Windows.zip**. The automatic **Source code** archives don’t contain the app.
2. **[Verify the download](#verify-your-download).** The EXE and installer are unsigned, so Windows may show a warning.
3. **Extract the files.** In File Explorer, right-click the ZIP and choose **Extract All** → **Extract**.
4. **Choose one way to run it.** Both options use the same saved settings.

| File | What to do |
| --- | --- |
| **Rift Reset.exe** | Double-click to run without installing. If you pin it to the taskbar, keep the file in a permanent folder. |
| **Rift Reset Setup.msi** | Double-click to install for your Windows account. Launch from the desktop or Start menu. |
| **Read me.txt** | Open the offline instructions in any text editor. |

## Start or restart League

Open Rift Reset and choose a monitor. Your apps keep running until you choose an action.

| Button | What happens |
| --- | --- |
| **Start League** | Asks Riot Client to open the live version of League of Legends. Nothing closes. |
| **Restart League** | Force-closes the League and Riot clients, waits for them to exit, then asks Riot Client to open League again. Companion apps stay open. |
| **Close all** | Force-closes every [selected app](#choose-apps), including hidden selections. Nothing reopens automatically. |

Both League buttons work even with an empty list. Rift Reset checks the installed Riot Client’s signature and uses the same launch options as Riot’s Windows shortcut. Follow any sign-in or update prompts in Riot Client.

> [!WARNING]
> **Save your work and finish matches and updates first.** Restart League stops if it detects an active League game, VALORANT or the PBE client. Closing Riot Client can interrupt other Riot downloads. **Close all** can end a match or discard unsaved work.

## After a Vanguard error

If League won’t reopen, note the full **VAN code** and check [Riot’s error guide](https://support.riotgames.com/en-us/riot/performance/vanguard-error-codes). For [VAN 59](https://support.riotgames.com/en-us/riot/performance/error-van-59), Riot recommends restarting Riot Client first. If the client is stuck, Rift Reset can close its processes without a trip to Task Manager.

- **To restart just League and Riot Client**, choose **Restart League**. It leaves Blitz, Porofessor and Archon open even if you selected them for **Close all**.
- **To close other apps too**, review the icons and include **League** and **Riot Client**. Choose **Close all** and wait for confirmation. Select **Start League** or reopen League through Riot Client yourself. Reopen companion apps as needed.

**Vanguard excluded** means Rift Reset skips Vanguard. It doesn’t check or repair Vanguard, change Windows security settings or replace a required PC restart. Other errors, such as [VAN 57](https://support.riotgames.com/en-us/riot/performance/error-van-57), have different steps. If the error returns, follow the instructions for your code or [contact Riot Support](https://support.riotgames.com/en-us/riot/tickets/submit).

## Choose apps

The default list includes **League of Legends** (including PBE), **Riot Client**, **Blitz**, **Porofessor Standalone** and **Archon App**. Closing Riot Client can interrupt launcher features for other Riot games.

- **Add an app.** Click **+** to restore a default app, pick an open desktop app or use **Browse…** for a local `.exe`. Click the back arrow or press **Esc** to cancel.
- **Remove an app.** Hover over its icon or press **Tab** until its **×** appears. Select the **×** to take it off the list. The app stays open.
- **Show or hide icons.** Use the up or down arrow. Scroll to see extra rows. Hidden apps stay selected. The count between the arrows shows selected apps. The line below the button can show a status or a count of running processes. One app can have several processes.

<details>
<summary><strong>See the monitor picker and app list</strong></summary>

Each time you open or restore Rift Reset, the picker appears on the screen with your pointer. Choose a screen even if you only have one. Minimize and restore to switch monitors.

<p align="center">
  <img src="./Monitor%20selection.png" width="392" alt="Choose the left, main or right monitor">
</p>

Check the list and the message under the button before you click **Close all**.

<p align="center">
  <img src="./Rift%20Reset.png" width="392" alt="Five apps selected with a warning that a match is running">
</p>

</details>

<details>
<summary><strong>Window size and always-on-top behavior</strong></summary>

Hover over the title bar to reveal the gold slider. Drag to preview a size, then release to resize. Scroll over the slider to move one step at a time. Click the percentage to return to **100%**.

The available sizes are **75%, 100%, 125%, 150%, 175% and 200%**, limited by your screen space. Rift Reset remembers your choice.

Rift Reset stays on top of other apps and steps behind League when the game or client has focus. Opening Rift Reset again brings back the same window in your Windows session. The title bar’s **–** and **×** minimize or exit without resetting anything.

</details>

<details>
<summary><strong>What happens when I click Close all?</strong></summary>

Rift Reset force-closes selected processes in your Windows session. For a custom EXE, that includes every running copy at the exact path you chose. Nothing relaunches automatically.

The power icon spins while Rift Reset checks for remaining processes. A white check on green confirms the selected processes are closed. The button turns gold again after about 2½ seconds. Click the check to dismiss it sooner. It also clears when you edit the list or a selected app starts again.

</details>

## Troubleshooting

**Riot Client not found or unverified**<br>
Check that you can open the official Riot Client and launch League from it. Finish any updates and try again. Rift Reset needs a verified launcher before it can restart the clients.

**Restart paused**<br>
Rift Reset couldn’t verify a client process. Finish any game or update, exit League and Riot Client normally and choose **Start League**.

**No apps selected**  
Use **+** to add at least one app. **Close all** stays disabled while the list is empty.

**Selected apps are already closed**  
Rift Reset found no matching processes. Check the list or choose **Start League** to open League.

**Some processes could not be verified** or **Some apps may still be open**<br>
Close the remaining app normally and check Task Manager. Leave Vanguard alone. If the app runs as administrator and you use the GitHub version, [verify the ZIP](#verify-your-download) before choosing **Run as administrator** on Rift Reset.

<details>
<summary><strong>Missing files, unexpected folders or apps you can’t add</strong></summary>

- **The ZIP contains no EXE.** Download the Windows ZIP from [Assets](https://github.com/GoetiaWW/Rift-Reset/releases/tag/v1.4.0) and extract it before opening the app.
- **Ignoring a match in an unexpected folder.** A process name matched but its folder didn’t. Rift Reset skipped it. Check the installation location before closing it manually.
- **A custom app stopped closing after an update.** Remove the old icon and use **Browse…** to add the new EXE path.
- **This executable cannot be added.** Choose the desktop app itself. Rift Reset excludes Vanguard, Windows components and some shared processes.

</details>

## Verify your download

This check applies only to the **GitHub ZIP**. Open the folder containing the ZIP in File Explorer. Click the address bar, type `powershell` and press **Enter**. Run this command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Rift-Reset-1.4.0-Windows.zip" | Format-List Hash
```

Compare the full result with the **SHA-256 for the v1.4.0 Windows ZIP** below. Uppercase and lowercase letters are equivalent.

```text
31265323d8200866c8b793e2a76c1eadcd597fe7e41468d72a55e22885c7535d
```

If the hashes differ, **do not run the files**. Download a fresh copy from the [official release](https://github.com/GoetiaWW/Rift-Reset/releases/tag/v1.4.0).

## Settings, updates and removal

**Microsoft Store.** Get updates through Microsoft Store. To uninstall Rift Reset and remove its packaged settings, open Windows **Settings → Apps** and select **Rift Reset → Uninstall**.

### GitHub versions

<details>
<summary><strong>Find your settings or restore the original five apps</strong></summary>

Rift Reset saves the app list on your PC in `%LOCALAPPDATA%\Dev.Goetia\Rift Reset\apps.txt` after your first change. It saves the window size separately in `apps.size` in the same folder.

To restore the defaults, exit Rift Reset and open `%LOCALAPPDATA%\Dev.Goetia\Rift Reset` in File Explorer. Rename `apps.txt` to `apps-old.txt` and reopen Rift Reset. If the file is missing, the defaults are already in use.

</details>

- **Update.** Close Rift Reset, download the [latest release](https://github.com/GoetiaWW/Rift-Reset/releases/latest) and extract it. Run the new MSI for an installed copy or replace the portable EXE in its original folder.
- **Uninstall.** Remove the installed app in Windows **Settings → Apps → Installed apps** or **Apps & features**. For the portable version, close it and delete the extracted folder. Your settings stay on this PC until you remove them.

<p align="center">
  <img src="./assets/divider.svg" alt="" width="280">
</p>

<p align="center">
  <strong>By <a href="https://github.com/GoetiaWW">Dev.Goetia</a></strong> &nbsp; · &nbsp; <a href="https://github.com/GoetiaWW/Rift-Reset/releases">All releases</a>
  <br>
  Rift Reset is an independent Windows utility unaffiliated with Riot Games.
</p>
