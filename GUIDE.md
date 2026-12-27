# Reclaim guide

[Tiếng Việt](HUONG-DAN.md) · [Main page](README.md)

Reclaim starts in Vietnamese. To change it: **Cài đặt** (the gear, bottom left) → **Ngôn ngữ** → **English**.

**Contents:** [Install](#install) · [Overview](#overview) · [Cleanup](#cleanup) · [Uninstall apps](#uninstall-apps) · [Startup](#startup) · [Disk space](#disk-space) · [Health](#health) · [Get things back](#get-things-back) · [Update Reclaim](#update-reclaim) · [Remove Reclaim](#remove-reclaim)

## Install

Needs Windows 10 version 2004 or later, or Windows 11, 64-bit. Reclaim has only been tried on Windows 11 so far.

1. Download `Reclaim-Setup-…-x64.exe` from the [download page](https://github.com/dev8-stack/reclaim-app/releases/latest).
2. Open it. If Windows shows "Windows protected your PC", select **More info**, then **Run anyway**. Windows warns because the installer has no digital signature yet.
3. Windows asks for administrator rights: select **Yes** and follow the installer.

No **Run anyway** button, or Windows blocks it completely? Smart App Control is on, or a company manages the PC. Do not turn off the protection of your PC just to install Reclaim; wait for a signed version.

<details><summary>Check that the download is intact (optional)</summary>

Open PowerShell in the folder with the file, run this and compare the result with the SHA-256 on the download page:

```powershell
Get-FileHash .\Reclaim-Setup-*-x64.exe
```
</details>

## Overview

The first screen. Reclaim checks four things: junk files, apps that start with Windows, health, and broken uninstall entries. This only reads; nothing changes.

![Overview](images/en/1-overview.png)

Select a line to open the screen that deals with it.

## Cleanup

![Cleanup](images/en/2-cleanup.png)

1. Look through the list. Safe items are already selected; anything worth knowing is written below the item.
2. Clear what you want to keep.
3. Select **Clean …** and confirm.

> **Cleanup deletes for good.** The **Recycle Bin** is not selected for you: emptying it also removes what Reclaim keeps there to restore.

Browser cookies, history and passwords are not touched.

## Uninstall apps

**Tools** → **Uninstall**.

![Uninstall](images/en/3-uninstall.png)

1. Choose an app on the left. Reclaim lists what will be removed.
2. Read **To delete**. **Same name only** holds items that share the name but may not belong to the app, so they are never selected for you. Leave them if unsure.
3. Select **Remove … items** and confirm. The app's own uninstaller runs first, then Reclaim removes the leftovers.

An app removed by its own uninstaller has to be installed again if you want it back.

## Startup

**Tools** → **Startup** shows the apps that run when you sign in.

![Startup](images/en/4-startup.png)

Use the switch to turn one off. The app stays installed and still opens as usual; it just no longer starts by itself. Turn it on again at any time.

## Disk space

**Tools** → **Disk space**: choose a drive or folder and select **Scan**.

![Disk space](images/en/5-disk.png)

The larger the box, the more space it takes. **Large files** and **Duplicates** help to find what can go. Files deleted here go to the Recycle Bin, unless you choose to delete them for good.

## Health

**Tools** → **Health** shows drives, battery, Windows security and recent system errors. It only reports; it repairs nothing.

## Get things back

Open **History**, choose a change, see what can be restored, then select **Restore**.

![History](images/en/6-history.png)

| Can be restored | Cannot be restored |
|---|---|
| Startup apps turned off | Junk that was cleaned |
| Files still in the Recycle Bin | Files you chose to delete for good |
| Settings Reclaim backed up while uninstalling | What the app's own uninstaller removed |

## Why do some buttons have a shield?

They change something shared by the whole PC, which needs administrator rights. Windows asks first, then Reclaim opens again on the same screen. Nothing changes until you confirm it in Reclaim.

## Update Reclaim

**Settings** → **Check for a new version**. If there is one, select **Open the download page**, close Reclaim, download the installer and install over the old version. Settings and history are kept.

With **Tell me about new versions** on, Reclaim asks GitHub each time it opens. It never downloads or installs by itself.

## Remove Reclaim

Windows **Settings** → **Apps** → **Installed apps** → **Reclaim** → **Uninstall**. The backups used to restore things stay in `C:\ProgramData\Reclaim`, the settings in `%LocalAppData%\Reclaim`. Delete both folders if you no longer need them.

## Need help?

**Help** in Reclaim answers the common questions. Still stuck? Send a screenshot to [phuong.dev8@outlook.com](mailto:phuong.dev8@outlook.com) or Telegram [@lunariovn](https://t.me/lunariovn).
