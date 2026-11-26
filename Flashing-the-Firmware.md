# Flash the firmware

Scripta is built with [PlatformIO](https://platformio.org), which downloads the ESP32 compiler and libraries for
you. You only need Python.

## 1. Install Python and PlatformIO

- **Windows**: install Python 3 from [python.org](https://www.python.org/downloads/) (tick *Add python.exe to PATH*),
  or run `winget install Python.Python.3.12`.
- **macOS**: `brew install python`. **Linux**: Python 3 is usually already installed.

Then, in a terminal:

```
python -m pip install --upgrade platformio
```

On Windows use **PowerShell or Command Prompt**, not Git Bash. PlatformIO refuses to run under MSYS shells.

## 2. Get the code

Either download the ZIP (green **Code** button on the [repository page](https://github.com/kfj314/scripta) >
**Download ZIP**) and unzip it, or:

```
git clone https://github.com/kfj314/scripta.git
cd scripta
```

## 3. Build and upload

Plug the board in with a USB-C **data** cable, then from the `scripta` folder:

```
python -m platformio run -t upload
```

The first build downloads the ESP32 toolchain and takes several minutes; later builds take well under a minute.
When it finishes you'll see `Hash of data verified` and `SUCCESS`, and the board restarts into Scripta.

**If the upload can't find the board or fails to connect:** hold **BOOT**, plug the USB cable in (or press reset),
release **BOOT**, and run the upload again. This forces the ESP32-S3 into its download mode. The board uses the
chip's built-in USB, so no driver is needed on Windows 10/11, macOS or Linux.

## 4. (Optional) Watch the log

```
python -m platformio device monitor
```

shows the serial log at 115200 baud. Useful when pairing a stubborn keyboard. Press Ctrl+C to exit.

## Updating later

Download the new version (or `git pull`) and run the same upload command. Your documents and settings live on the
SD card and in a separate settings area, so they survive firmware updates.

Next: **[First boot →](First-Boot)**
