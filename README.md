# Mind Maps

**Free, private mind mapping that runs entirely in your browser.** No account, no install, no uploads. It even works offline.

**▶ Use it now: [instantsolverlab.github.io/mind-maps](https://instantsolverlab.github.io/mind-maps/)**

Make mind maps with the keyboard or by touch. Add notes, links, checkboxes and colours. Open your XMind, FreeMind and OPML files, and export to PNG, PDF, SVG, Markdown and more. The whole app is a single HTML file, and your maps never leave your device.

<!-- Tutorial video: add your link here, e.g. [Watch the 6-minute tutorial](https://…) -->

---

## Why Mind Maps?

- **Private by design.** The page's security policy stops it from connecting to anything on the internet, so your maps can't be sent anywhere. They're saved in your browser, on your device.
- **Free.** No sign-up, no subscription, no ads. MIT licensed.
- **Works offline.** Save the page once and open it from your computer whenever you like, with or without a connection.
- **Nothing to install.** One HTML file that runs in any modern browser on Windows, macOS, Linux, ChromeOS, iPhone, iPad and Android.

## Getting started

### Use it online
Open **[instantsolverlab.github.io/mind-maps](https://instantsolverlab.github.io/mind-maps/)**. That's it.

### Use it fully offline
1. Open the link above.
2. Press **Ctrl + S** (**⌘ + S** on a Mac) and save the page to your computer.
3. Double-click the saved file any time to open Mind Maps, even with no internet connection.

You can also download `index.html` from this repository and open it directly.

> **Note:** each browser keeps its own maps, and so does each copy of the app. Maps made on the website aren't automatically visible in a saved copy, or in another browser. Use **Back up all maps** to move them (see [Saving and backups](#saving-and-backups)).

## Features

**Building maps**
- Add topics and subtopics with **Tab** and **Enter**, or with the toolbar buttons
- Start from a template: Blank, Brainstorm, Project plan, Meeting notes, Study notes or Decision (pros and cons)
- Multi-line topics (**Shift + Enter**)
- Drag a topic onto another to move it there
- Reorder topics with **Alt + ↑ / ↓**
- Copy, cut, paste and duplicate whole branches
- Undo and redo (up to 200 steps)

**Details on any topic** (topic panel)
- Background colours, plus a branch line colour for main branches
- Tasks with checkboxes; finished tasks are crossed off
- Notes, shown by a small icon on the topic
- Links that open with one click

**Finding your way around**
- Three layouts: **Map** (both sides), **Right** (logic chart) and **Tree** (org chart)
- Fold and unfold branches, one at a time or all at once; folded branches show how many topics they hide
- Find (**Ctrl + F**), which jumps to each match and opens folded branches
- Pan, zoom and fit to screen; scroll, drag, or pinch on touch screens

**Bring in your notes**
- Paste an indented list or a Markdown outline and every line becomes a topic. Headings, bullets, numbered lists, `[ ]` / `[x]` tasks, `> notes` and `[text](url)` links are all understood.
- Copying a branch gives you a tidy indented list to paste into an email or document.

## Opening and exporting files

| | Open (import) | Save (export) |
|---|:---:|:---:|
| XMind (`.xmind`) | ✓ | |
| FreeMind / Freeplane (`.mm`) | ✓ | ✓ |
| OPML (`.opml`) | ✓ | ✓ |
| Markdown outline (`.md`) | ✓ | ✓ |
| Text outline (`.txt`) | ✓ | ✓ |
| Mind Maps file / backup (`.json`) | ✓ | ✓ |
| Picture (`.png`) | | ✓ |
| Vector picture (`.svg`) | | ✓ |
| PDF (via your browser's print dialog) | | ✓ |

To open a file, use **Open a file…** on the home screen, or drag the file onto the window. Imported XMind maps keep their notes, links, folded branches and task markers.

## Saving and backups

- **Saving is automatic.** Every change is stored in your browser (IndexedDB); the label under the map title shows **Saved on this device**.
- **Back up all maps** (home screen) downloads every map as one `.json` file. To restore, open that file with **Open a file…** in any browser, on any computer.
- If your browser blocks storage (some private-browsing modes do), the app warns you that maps will only last until the tab is closed. Use **Export** to keep them.

Clearing your browser's site data deletes your maps, so make backups now and then.

## Keyboard shortcuts

On a Mac, use **⌘** where it says **Ctrl**.

| Shortcut | Action |
|---|---|
| **Tab** | Add a subtopic |
| **Enter** | Add a topic below (**Shift + Enter**: above) |
| **Shift + Tab** | Wrap the topic in a new parent |
| Just type, **Space** or **F2** | Edit the topic |
| **Shift + Enter** (while editing) | New line inside a topic |
| **Esc** (while editing) | Cancel the edit |
| **Delete** / **Backspace** | Delete the topic and everything inside it |
| Arrow keys | Move between topics |
| **Alt + ↑ / ↓** | Move the topic up or down |
| **/** or **.** | Fold or unfold |
| **Ctrl + Z** / **Ctrl + Y** (or **Ctrl + Shift + Z**) | Undo / redo |
| **Ctrl + C / X / V** | Copy, cut, paste a branch |
| **Ctrl + D** | Duplicate a branch |
| **Ctrl + F** | Find (**Enter** for the next match) |
| **Ctrl + 0** | Fit the map on screen |
| **Ctrl + = / −** | Zoom in / out |

**Mouse and touch:** double-click (or double-tap) a topic to edit it; double-click empty space to add a main branch; drag the background to move around; scroll or pinch to zoom.

The **?** button in the toolbar shows these shortcuts inside the app.

## For developers

The app is one self-contained file, `index.html`: HTML, CSS and plain JavaScript with no build step, no framework and no external requests. To change it, edit the file and refresh your browser. To host your own copy, put the file on any static host (GitHub Pages works out of the box).

It bundles [fflate](https://github.com/101arrowz/fflate) to read `.xmind` files, which are zip archives.

Bug reports and suggestions are welcome in [Issues](../../issues).

## License

[MIT](LICENSE) © 2026 Instant Solver Lab

Includes fflate, MIT License © 2026 Arjun Barrett.
