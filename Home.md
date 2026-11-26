# Scripta

**Scripta is a distraction-free writing deck you can build yourself.** It's a small reflective-screen computer that
does one thing: lets you write. You pair a Bluetooth keyboard, open a document and type. Your words are saved to a
microSD card and synced over Wi-Fi to a folder on your own computer or Raspberry Pi, where they show up next to the
rest of your notes (for example in an Obsidian vault).

![Scripta writing a note](https://raw.githubusercontent.com/kfj314/scripta/main/docs/preview_note.png)

## What makes it nice to write on

- **A reflective LCD** (400×300, no backlight) that reads like paper in daylight and sips power.
- **Markdown that styles itself as you type.** Headings, lists, checkboxes, **bold** and _italic_ show formatted; the
  markers only appear on the line you're editing.
- **Document types** (Novel chapter, Note, Journal, Outline, To-do, Plain text) that each bring their own font,
  spacing and templates.
- **Autosave** a few seconds after you stop typing, written so a dead battery can't corrupt a file.
- **Two-way sync** with your own server: no cloud account, nothing leaves your home network.

## How the pieces fit together

```
 Bluetooth keyboard ))) Scripta device  ── Wi-Fi ──>  Sync server on your network  ── Syncthing (optional) ──> your other computers
                        (ESP32-S3 + SD card)          (Windows tray app, or a Pi)
```

The device can't run Syncthing or Dropbox itself, so it talks **WebDAV** (a simple file-sharing protocol) to a small
server you run at home. That server just shares one folder. If that folder is also synced by Syncthing, Obsidian
Sync, OneDrive or similar, your writing flows everywhere else automatically.

## Build it, step by step

1. **[What you need](What-You-Need)**: the board, a microSD card, a keyboard, and optionally a battery and case.
2. **[Flash the firmware](Flashing-the-Firmware)**: install PlatformIO and upload Scripta to the board.
3. **[First boot](First-Boot)**: prepare the card, pair your keyboard, create your first document.
4. **[Writing on Scripta](Writing-on-Scripta)**: document types, markdown, shortcuts, fonts and settings.
5. **[Set up sync](Setting-Up-Sync)**: connect to Wi-Fi and point the device at your server.
   - **[Sync server on Windows](Sync-Server-Windows)**: a tray app with a start/stop window.
   - **[Sync server on a Raspberry Pi](Sync-Server-Raspberry-Pi)**: always on, a few watts.
6. **[Case and CAD files](Case-and-CAD)**: printable enclosure (coming soon).

Stuck? See **[Troubleshooting](Troubleshooting)**.

## Status

Scripta is a hobby project, shared as is. It runs daily on the author's own device, but expect some rough edges.
Bug reports and photos of your build are welcome in [Issues](https://github.com/kfj314/scripta/issues).
