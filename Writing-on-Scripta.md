# Writing on Scripta

![Novel chapter preset](https://raw.githubusercontent.com/kfj314/scripta/main/docs/preview_novel.png)

## Markdown that styles itself

Scripta files are plain Markdown (`.md`) or text (`.txt`), so they open anywhere. As you type, the formatting is
shown live and the markers hide themselves, except on the line the cursor is on, so you can still edit them.

| Type this | You get |
|---|---|
| `# `, `## `, `### ` | headings, three sizes |
| `- ` | bullet list (Tab / Shift+Tab to indent or outdent, two levels) |
| `1. ` | numbered list that renumbers itself |
| `- [ ] ` | checkbox; **Ctrl+Enter** ticks it |
| `**bold**`, `_italic_` | bold and italic |
| `---` | horizontal rule |

**Enter** continues a list; **Enter** on an empty list item ends it. The **Novel chapter** type indents first lines,
removes paragraph gaps and centers the H1 chapter title.

### YAML properties

Notes from Obsidian and similar apps often start with a block of properties (YAML front matter) between two `---`
lines. **Settings > YAML properties** decides what Scripta does with it:

| Choice | What you see |
|---|---|
| **show** | the whole block, in slightly smaller text |
| **hide, open below** | the block is collapsed and files open on the first line after it; move the cursor up into it to expand and edit it |
| **hide + lock** | only the opening `---` shows, as a reminder the file has properties; the cursor stays below it and the block can't be changed |

Only `.md` files are affected, and only when the very first line is `---`.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| **Esc** | open the menu / go back |
| **Ctrl+S** | save now |
| **Ctrl+O** | open and manage files |
| **Ctrl+N** | new file |
| **Ctrl+Z / Ctrl+Y** | undo / redo |
| **Ctrl+B / Ctrl+I** | bold / italic the current word |
| **Ctrl+1 / 2 / 3**, **Ctrl+0** | heading level / back to plain text |
| **Ctrl+L / Ctrl+K** | bullets / numbered list |
| **Ctrl+Enter** | tick or untick a checkbox |
| **Tab / Shift+Tab** | indent / outdent a list item |
| **Ctrl+= / Ctrl+-** | text size up / down |
| **Ctrl+F** | next font |
| **Ctrl+D** | light / dark |
| **Ctrl+G** | set a word goal for this session |
| **Ctrl+R** or **F5** | sync now |
| **Ctrl+Q**, or hold **KEY** | sleep |
| **Ctrl+H** | shortcuts help on screen |

**Cmd** works as **Ctrl** on Mac-layout keyboards. A printable card is in
[`docs/shortcuts.html`](https://github.com/kfj314/scripta/blob/main/docs/shortcuts.html).

## Files

**Ctrl+O** opens the file browser: open, create folders, rename, move and delete. Only `.md` and `.txt` files open
in the editor; anything else on the card is left alone.

## The status bar

Along the bottom: file name, word count and progress toward your goal, Bluetooth and Wi-Fi state, clock and
battery percentage. Turn it off in **Settings > Status bar while writing** for a completely clean page.

## Settings worth knowing

| Setting | What it does |
|---|---|
| **Dark theme** | light text on dark |
| **Typewriter scrolling** | keeps the line you're typing at a fixed height on screen |
| **YAML properties** | show, hide or hide and lock the properties block at the top of `.md` files ([details](#yaml-properties)) |
| **Autosave after** | 5 to 120 seconds of quiet before saving |
| **Word goal** | default session goal shown in the status bar |
| **Sleep after idle** | minutes before deep sleep; press **BOOT** or **KEY** to wake (a keyboard can't wake it) |
| **Formatting by document type** | font, size, spacing and indent for each document type |

## Fonts

Built in: Serif, Sans and Mono, each at six sizes (8 to 24 pt). To add your own, copy `.ttf` files into a `/fonts`
folder on the SD card and choose **Settings > Rescan fonts on card**. They're rendered in crisp 1-bit for the
reflective screen; bold and italic are generated automatically. Curly quotes, dashes and ellipses are shown as
their plain ASCII equivalents.

## Not there (yet)

Text selection and copy/paste, find and replace.

Next: **[Set up sync →](Setting-Up-Sync)**
