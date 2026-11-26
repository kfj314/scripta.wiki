# Sync server on Windows

**Scripta Sync Server** is a small tray app for Windows 10 and 11. It shares one folder on your PC with the Scripta,
and gives you a window to start and stop the server, see what to type into the device, and choose whether it
starts by itself.

![Scripta Sync Server icon](https://raw.githubusercontent.com/kfj314/scripta/main/tools/sync-server/icon-preview.png)

Under the hood it runs [rclone](https://rclone.org), a well-known open-source file tool, in WebDAV server mode.

## Install

1. On the [repository page](https://github.com/kfj314/scripta) click the green **Code** button >
   **Download ZIP**, and unzip it anywhere (your Downloads folder is fine).
2. Open the `tools\sync-server` folder and double-click **`Install.cmd`**.

A terminal window walks through four steps:

| Step | What happens |
|---|---|
| **rclone** | If it isn't installed, you're asked whether to install it with `winget` (Windows' built-in package manager). Answer **Y**. |
| **Build** | The app is compiled on your PC with the C# compiler that ships with Windows. Nothing else is downloaded, and because it's built locally Windows doesn't flag it as an unknown download. |
| **Firewall** | Windows asks for admin permission once. This adds a rule that lets devices **on your local network only** reach the server's port (8080). |
| **Launch** | The app opens and adds **Scripta Sync Server** to the Start menu and desktop. |

## First run

The app creates a folder **`Documents\Scripta`** to share and a random four-word password. You can change both:

- **Vault folder**: click **...** to share a different folder, for example your Obsidian vault or a
  Syncthing folder. The device can then sync any folder *inside* it.
- **Password**: type a new one. Easy-to-type passwords are kinder when entering them on the device.

Press **Start server**. The dot turns green and the **Device URL** shows the address to use, e.g.
`http://192.168.1.20:8080`.

Then follow **[Set up sync](Setting-Up-Sync)** on the device, adding a folder name to the URL
(e.g. `http://192.168.1.20:8080/Scripta`).

## The window

| Part | |
|---|---|
| **Status** | green dot = running, red = stopped, amber = starting or stopping |
| **Device URL** + **Copy** | this PC's address on your network; add `/<folder>` on the device |
| **User / Password** | **Show** reveals the password so you can copy it to the device |
| **Vault folder** | the folder being shared |
| **Start the server when this app opens** | off by default |
| **Open this app in the tray when I sign in to Windows** | off by default. Tick both for an always-on server while you're signed in. |
| **Restart / Browse / Folder / Log** | restart rclone, view the shared folder in a browser, open it in Explorer, or read the server log |

Closing the window keeps the app running in the **system tray** (bottom right). The tray icon has a green or red
dot; left-click it to open the window, right-click for Start/Stop, Restart, Copy URL and **Quit**. Quitting stops
the server.

## Settings file

Everything is stored in `settings.ini` in `%LOCALAPPDATA%\Programs\ScriptaSyncServer`. You can edit it while the app
is closed. If you change `Port`, run the installer again with the new port so the firewall rule matches:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1 -Port 8090
```

## Updating

Download the new ZIP and run `Install.cmd` again. Your settings are kept.

## Uninstall

From the `tools\sync-server` folder:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1 -Uninstall
```

This removes the app, its shortcuts, the sign-in entry and the firewall rule. Your shared folder and rclone are
left alone (remove rclone with `winget uninstall Rclone.Rclone` if you like).

## Tips

- **Give the PC a fixed IP address** (a DHCP reservation in your router) so the device's URL keeps working.
- If your Wi-Fi is set to the **Public** network type, the firewall rule still allows only your local subnet.
- The PC must be on and the server running for the device to sync. For an always-on server, consider a
  [Raspberry Pi](Sync-Server-Raspberry-Pi).
