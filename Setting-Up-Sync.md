# Set up sync

Sync keeps a folder on the Scripta's SD card and a folder on your server identical, in both directions. Write on
the device, and the file appears on your computer; edit it on your computer, and the device picks up the change
next time it syncs.

## How it works

The Scripta talks **WebDAV** to a small server on your home network. The server shares one folder from that
machine (the *vault folder*). Point the device at a folder inside it, and press **Ctrl+R**.

On each sync the device compares both sides with what it remembers from the last sync:

- **Changed on one side only**: the changed copy is copied across.
- **Changed on both sides**: nothing is lost. Both are kept, and the server's version is saved next to yours as
  `name.conflict.md`.
- **Deleted on one side**: the deletion is copied to the other side.
- **New on one side**: copied to the other.

The device remembers this per server folder and card folder. If you change either one, it starts fresh, so
switching folders never deletes anything.

## Step 1: Set up a server

Pick one:

- **[Windows PC](Sync-Server-Windows)**: install a tray app; start and stop it from a window.
- **[Raspberry Pi / Linux](Sync-Server-Raspberry-Pi)**: always on, starts at boot.

Either one ends by showing you a **URL**, a **user name** and a **password**. Keep them handy.

**Give the server a fixed IP address.** The device connects to the address exactly as you type it, so if your
router hands the server a new address the sync stops working. In your router's settings, look for *DHCP
reservation* or *static lease* and reserve the server's current address.

## Step 2: Connect the Scripta to Wi-Fi

From the menu (**Esc**): **Wi-Fi & sync > Connect to a network...**, pick your network and type its password.

### No keyboard handy? Use your phone

**Wi-Fi & sync > Setup from phone (hotspot)** makes the Scripta start its own Wi-Fi network:

1. On your phone, join **`Scripta-Setup`** (password **`scripta123`**).
2. Open the address shown on the Scripta's screen in your phone's browser.
3. Fill in your home Wi-Fi and the sync server details, and save.

## Step 3: Enter the server details

**Wi-Fi & sync**, section *Sync server (WebDAV)*:

| Setting | What to enter |
|---|---|
| **Server URL** | The server's URL plus a folder inside its vault folder, e.g. `http://192.168.1.20:8080/Scripta`. **That folder must already exist on the server.** Create it there first if needed. |
| **User** | from the server (default `scripta`) |
| **Password** | from the server |
| **Folder to sync** | the folder on the SD card to mirror, e.g. `/Scripta`. Use one card folder per server folder. Leaving it at `/` syncs the *whole card*, including the `fonts` folder. |

## Step 4: Sync

Press **Ctrl+R** (or **F5**). The screen shows progress: *Reading server...*, *Up: file*, *Down: file*. The first
sync copies everything across; later syncs only move what changed.

To sync automatically, turn on **Wi-Fi & sync > Auto-sync when idle** and choose how often. It runs when you've
stopped typing and the document is saved.

## Other ways to move files

- **Wi-Fi file transfer**: **Wi-Fi & sync > Wi-Fi file transfer** turns the Scripta into a little web server. Open
  the address it shows in any browser on your network to upload, download, rename and delete files. Press **Esc** to
  stop it.
- **Take the card out.** It's a normal FAT32 card.

## Security notes

The sync server uses plain HTTP and a password. That's fine on your home network, but **don't forward the port on
your router** or expose it to the internet. The device accepts HTTPS URLs, but does not verify the certificate.

Problems? See **[Troubleshooting](Troubleshooting)**.
