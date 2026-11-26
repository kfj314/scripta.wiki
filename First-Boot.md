# First boot

## 1. Put in the microSD card

Insert a **FAT32** card before powering on. The splash screen says *SD card ready*. If it says *no SD card found*,
Scripta still works but saves to a small area of internal flash; check the card is FAT32 and fully inserted, then
restart.

Scripta keeps its own bookkeeping in a hidden `/.scripta` folder on the card (document types, sync state).
Leave it there.

## 2. Find your way with the buttons

Until a keyboard is paired, the two buttons on the board drive the menus:

| Button | Action |
|---|---|
| **BOOT** | move down (hold: move up) |
| **KEY** | select |
| **BOOT + KEY**, held about 1.5 s | jump straight to the Bluetooth screen and start scanning |

## 3. Pair your keyboard

1. From the home screen choose **Bluetooth keyboard**, then **Scan**.
2. Put the keyboard into pairing mode (usually a long press on a Bluetooth or Fn key; see its manual).
3. Pick it from the list.
4. If a 6-digit code appears, type it on the keyboard and press **Enter**.

From then on the keyboard reconnects by itself whenever it's switched on. Up to three keyboards are remembered;
whichever one is on connects. You can forget keyboards from the same screen.

## 4. Create your first document

Press **Ctrl+N** (or choose **New file** on the home screen) and pick a type:

| Type | Feels like |
|---|---|
| **Novel chapter** | indented first lines, no gaps between paragraphs, centered chapter title |
| **Note** | general notes with headings and lists |
| **Journal** | named after today's date, starting with the date as its heading |
| **Outline** | nested bullet lists |
| **To-do** | checkbox lists |
| **Plain text** | no styling at all |

The type decides the font, spacing and starting template, and is remembered per file. Give the file a name and
start typing. It saves itself a few seconds after you pause; **Ctrl+S** saves immediately.

## 5. Set the clock

The status bar shows the time, and Journal entries use the date. Either set it by hand in **Settings > Set clock**,
or connect to Wi-Fi and use **Wi-Fi & sync > Set time from internet**. Set your **Time zone** in Settings
(POSIX format, e.g. `EST5EDT,M3.2.0,M11.1.0` or `GMT0BST,M3.5.0/1,M10.5.0`).

## If the screen looks inverted

The panel's pixel polarity can differ between batches. If text appears light on dark when you expected the
opposite, toggle **Settings > Dark theme**.

Next: **[Writing on Scripta →](Writing-on-Scripta)**
