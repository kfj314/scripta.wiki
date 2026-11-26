# Troubleshooting

## Sync

**"Sync failed PROPFIND → 401"**
The server rejected the user name or password. Re-enter the password on the device (**Wi-Fi & sync > Password**);
it's case-sensitive and hidden while you type, so typos are easy. On Windows press **Show** in the app to see it; on
a Pi run `sudo cat /etc/scripta-webdav.env`.

**"Sync failed PROPFIND → 404"**
The folder at the end of the Server URL doesn't exist on the server. Create it inside the shared folder (or fix the
spelling) and sync again.

**"Server unreachable" / sync times out**
- Is the server running? (Green dot in the Windows app; `sudo ./setup.sh --status` on a Pi.)
- Is the IP address in the URL still right? Routers can hand out new addresses. Reserve one for the server.
- On Windows, was the firewall prompt approved? Re-run `Install.cmd` to add the rule.
- Is the Scripta on the same network as the server (not a guest network)?

**Files from the device don't appear on the computer**
Check **Folder to sync** on the device: only that card folder is synced. Make sure you're looking inside the right
folder on the server (the one named at the end of the Server URL).

**Files changed on the computer don't reach the device**
Press **Ctrl+R** to sync. If you're running rclone yourself, add `--dir-cache-time 1s`; by default it only notices
changes every five minutes. The Windows app and Pi setup already do this.

**A `.conflict.md` file appeared**
The same file was edited on both sides between syncs. Both versions are kept: compare them, keep what you want and
delete the other.

## Keyboard

**The keyboard doesn't show up when scanning**
Make sure it's in pairing mode (often a blinking light) and that it's a **Bluetooth Low Energy** keyboard. Older
classic-Bluetooth-only keyboards won't appear. Unpair it from your phone or computer first if it's connected
there.

**It pairs but some keys don't work**
Scripta reads the standard boot-keyboard report. Run `python -m platformio device monitor` while typing and open an
[issue](https://github.com/kfj314/scripta/issues) with the log and the keyboard model.

**It won't reconnect**
Switch the keyboard off and on, or use **Bluetooth keyboard > Forget** and pair again. Hold **BOOT + KEY** for
about 1.5 seconds to jump to the Bluetooth screen at any time.

## Device

**"No SD card found"**
The card must be FAT32. Cards over 32 GB usually come as exFAT and need reformatting (on Windows, use a tool like
the SD Association's formatter or `guiformat`). Reseat the card and restart.

**The screen looks inverted**
Toggle **Settings > Dark theme**.

**It won't wake up**
Press **BOOT** or **KEY**. The keyboard can't wake the device from deep sleep.

**Battery percentage jumps around while charging**
Expected. It's estimated from the battery voltage, which reads high while charging.

**Upload fails when flashing**
Hold **BOOT** while plugging in the USB cable, then upload again. Use a data cable, not a charge-only one. On
Windows run PlatformIO from PowerShell or Command Prompt, not Git Bash.

Still stuck? Open an [issue](https://github.com/kfj314/scripta/issues) with what you tried and what the screen says.
