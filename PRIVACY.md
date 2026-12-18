# Rift Reset privacy policy

**By Dev.Goetia** · Windows desktop app · Version 1.4.0

Rift Reset runs on your PC. It has no account system, advertising, analytics or crash reporting. The app does not send your app list, process details or settings to Dev.Goetia or other parties.

## What the app reads

While open, Rift Reset checks local process names, identifiers, Windows sessions and executable paths to identify selected apps. It reads window information to display open apps and to keep its window behind League when relevant. It reads display sizes and the pointer position to place the monitor picker. It reads installed-app entries and icon files to show app icons.

Clicking **Close all** tells the app to force-close matching processes in your Windows session. Closing a process can discard unsaved work. Rift Reset does not keep a history of processes it closed.

**Start League** and **Restart League** use local Riot installation records and the launcher's digital signature to locate Riot Client. They ask Riot Client to open the live version of League of Legends. **Restart League** first checks for running games and force-closes the League and Riot clients when safe to proceed. These commands do not send Riot Client your selected app list or saved preferences. Rift Reset does not request your Riot account credentials. Riot Client handles sign-in, updates and its own network connections.

## What stays on your device

Rift Reset saves your selections and window size in local settings files called `apps.txt` and `apps.size`. Custom selections may include full file paths containing a Windows username or personal folder name. The settings are plain text protected by the access permissions of your Windows profile. Rift Reset does not encrypt them separately. Other software with access to the same files may be able to read them.

## Your choices

Use the arrow to show the selected apps. Hover over an icon and choose **×** to remove the selection. The **+** button lets you add an app. Click the size percentage to reset the window to 100%. Exit Rift Reset to stop its checks.

For a Microsoft Store installation, you can remove the app and its packaged settings through Windows Settings. For portable or MSI installations, exit the app and open `%LOCALAPPDATA%\Dev.Goetia\Rift Reset` in File Explorer. You can read or delete the two settings files there. If you have used both versions, check for remaining settings from the other installation.

## Other services

Windows, Microsoft Store and GitHub handle their own operating system, installation and download data under their respective privacy policies. This policy covers Rift Reset itself.

[Rift Reset instructions and troubleshooting](https://github.com/GoetiaWW/Rift-Reset#troubleshooting)
