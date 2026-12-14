# Adem Flow

**Study command center by Adem Manai.** A desktop app for Windows to plan your semester and prepare for exams: courses split into chapters and topics, a drag-and-drop weekly planner, tasks, a focus timer with reflections, exam readiness tracking, statistics, reminders and backups.

Everything runs offline. Your data stays on your own computer, in your own Windows account. No account, no tracking.

## Download

**[⬇ Download the latest version](https://github.com/ademmanai-lgt/adem-flow/releases/latest)**

On the release page, under **Assets**, choose one file:

| File | For |
|---|---|
| `Adem-Flow-Setup-<version>.exe` | **Most people.** Installs Adem Flow for your Windows account. No administrator rights needed. |
| `Adem-Flow-<version>-win-x64-portable.zip` | PCs where you can't install software (school or work). Unzip, then run `Adem Flow.exe`. |
| `SHA256SUMS.txt` | Optional. Lets you check the download is genuine (see below). |

Requirements: Windows 10 or 11, 64-bit, about 330 MB of disk space.

## Install

1. Download `Adem-Flow-Setup-<version>.exe` and double-click it.
2. Windows may show **"Windows protected your PC"**. This appears because the app isn't signed with a paid certificate, not because something is wrong. Click **More info**, then **Run anyway**.
3. Read the license agreement and click **I Agree**.
4. Choose whether you want a desktop shortcut, then click **Install**.
5. Adem Flow opens to an empty welcome screen. Add your own courses and start planning.

**Updating:** download the newer setup file and install it over the old one. Your data is kept.

**Uninstalling:** Settings → Apps → Installed apps → Adem Flow → Uninstall. Your study data stays in `%APPDATA%\Adem Flow\` so a reinstall brings it back. Delete that folder to erase it completely.

## Check the download (optional)

Open Command Prompt in your Downloads folder and run:

```
certutil -hashfile Adem-Flow-Setup-0.2.1.exe SHA256
```

The code it prints must match the line for that file in `SHA256SUMS.txt` on the release page. If it doesn't, delete the file and download it again from this page only.

## Sharing

Please share the link to this page, not the file itself. Downloads are only official from here.

## License

Adem Flow is free for personal use, but it is **not** open source. © 2026 Adem Manai, all rights reserved. Copying, modifying, reverse engineering, re-uploading or redistributing the app is not allowed without written permission. See the full [license agreement](EULA.txt).

This repository contains only downloads. The source code is private.
