# What you need

## The device

| Part | Notes |
|---|---|
| **Waveshare ESP32-S3-RLCD-4.2** | The whole computer: ESP32-S3 with 16 MB flash and PSRAM, a 4.2" 400×300 reflective LCD, microSD slot, real-time clock, battery voltage sensing, and two buttons (**BOOT** and **KEY**). Scripta is written for this board specifically; other boards will need pin changes in `src/config.h`. |
| **microSD card** | Any size; formatted **FAT32**. Cards up to 32 GB are FAT32 out of the box. Larger cards need reformatting to FAT32. Without a card Scripta falls back to a small area of internal flash. |
| **Bluetooth (BLE) keyboard** | Most compact Bluetooth keyboards work. Scripta uses the standard "boot keyboard" report that nearly every BLE keyboard supports. Classic-Bluetooth-only keyboards (no BLE) won't pair. Up to three keyboards are remembered. |
| **USB-C data cable** | For flashing the firmware and charging. A charge-only cable won't work for flashing. |
| **Battery** (optional) | A single-cell Li-ion/LiPo battery to make it portable. Check Waveshare's documentation for the board's battery connector and charging details before buying. |
| **Case** (optional) | See [Case and CAD](Case-and-CAD). The board works fine bare on a desk while you build. |

## For syncing (optional but recommended)

One of:

- **A Windows 10/11 PC** on the same network. See [Sync server on Windows](Sync-Server-Windows).
- **A Raspberry Pi** (any model with networking, including a Pi Zero 2 W) or another Linux machine. See
  [Sync server on a Raspberry Pi](Sync-Server-Raspberry-Pi).
- **Anything that can run [rclone](https://rclone.org)**: a Mac, a NAS, a home server.

You can skip sync entirely and move files with the built-in **Wi-Fi file transfer** page (a browser file manager
served by the device) or by taking the SD card out.

## For building the firmware

- A computer (Windows, macOS or Linux) with **Python 3** to install PlatformIO.
- About 1 GB of disk space for PlatformIO's ESP32 toolchain, downloaded automatically on the first build.

Next: **[Flash the firmware →](Flashing-the-Firmware)**
