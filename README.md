# Cards with Friends

A virtual card table for 2–4 friends. Play any card game you already know, with voice and video. The game doesn't
enforce rules; you do, like at a real table.

This repository holds the game's automatic updates. The installer is on the game's private itch.io page; the
friend who invited you sends the link and a download key.

## Install (Windows 10 or 11)

1. Open the itch.io link from your invite, download **CardsWithFriends-win-Setup.exe** and run it. You only do this
   once; after that the game updates itself.
2. Windows may say **"Windows protected your PC"**, because the game isn't signed. Click **More info**, then
   **Run anyway**.
3. The game installs for your Windows user only (no administrator needed), adds **Cards with Friends** to the Start
   menu and the desktop, and starts.

If you played a zip copy from itch.io before: install once with the steps above, then delete the old folder. Your
name and settings carry over.

## First launch

- **Firewall:** if Windows Defender Firewall asks about Cards with Friends, allow it on **private networks**. Voice
  and video need it.
- **Camera and microphone:** if your camera or microphone doesn't show up, open Windows **Settings → Privacy &
  security → Camera** (and **Microphone**) and turn on **Let desktop apps access your camera** (microphone). Only one
  app can use the camera at a time, so close video calls first.

## Playing

1. Type your name on the main menu.
2. One friend clicks **Host a table**, picks a room name and an optional password, and creates the table.
3. Everyone else clicks **Join a table** and types the same room name and password.
4. In the lobby, turn on your camera and microphone and click **I'm ready**. When everyone is ready, the host
   clicks **Start game**.

Right-click cards and piles for everything you can do with them. Settings → Controls lists the keyboard shortcuts.

## Updates

Updates are automatic. When a new version is out, the game downloads it at launch, shows what's new, and restarts
into it. Everyone at a table needs the same version, so let the update finish.

## Something went wrong?

Click **Logs** on the main menu. It opens the folder with `Player.log` (this run) and `Player-prev.log` (the run
before). Send both, and say roughly what happened and when.

## Uninstall

Windows **Settings → Apps → Installed apps → Cards with Friends → Uninstall**. Your name and settings stay on your
computer, in `%USERPROFILE%\AppData\LocalLow\DefaultCompany\Cards with Friends`.
