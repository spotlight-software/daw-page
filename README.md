# DAW Page
**Free notepad for your DAW, by SpotLight Software**

> ⚠️ **Alpha version (v0.2.0)** – early development. Features are still being added and changed, so expect bugs. Your feedback helps a lot!

![DAW Page](DAW-Page.png)

DAW Page is a notepad that runs inside your DAW as a VST3 plugin, or on its own as a portable program (Standalone). Write lyrics, mix notes, ideas and tables right where you make your music.

📖 **[Quick User Manual (PDF)](DAWPage_Quick_User_Manual_0.2.0.pdf)** – also included in both zips.

---

## What's new in v0.2.0
- **Home screen** (Ctrl+Alt+H) – new project, last projects, templates and favourites as cards
- **Linked tables** – a table can be loaded from another DAW Page document and refreshed
- **Calc tables** – the first row is an ordinary row, white cell and formula editor
- **A4 Paper look** – white sheet, black edges, grey margins (on the screen only)
- **Presets** for New group, New table and New Calc table, plus "New table from Excel (clipboard)"
- **Text group** with attached groups and magnet (Alt + drag)
- **INFO bar** and **drawing layers** (up to 5) with the text tool
- **Auto Save** with a restore question on close (Standalone)
- **Automatic language** (according to Windows) and settings search in English, German and Croatian
- **SLS Updater** – updates the Standalone and the VST3 from inside the program

See the [release notes](../../releases/latest) for all changes.

---

## Features

- **VST3 plugin and Standalone** – the same notepad inside and outside your DAW, with shared settings and colours
- **A4 page** with 2.5 cm margins, **printing** and **PDF export**
- **Groups** – blocks of text you place freely on the page, with a title and a frame; they print exactly where they are
- **Calc Table** – a small table with calculations (=BPM() and =DELAY() can follow your DAW tempo)
- **Floating toolbar for tables** – bold, italic, alignment, colours, borders, merge cells, rows and columns, AutoSUM, number format (on/off in Settings → Tables)
- **Undo / Redo** (Ctrl+Z / Ctrl+Y) in text, groups and tables
- **Paper mode** (under A4) – white page with black text; group bodies, tables and Calc Tables turn white, which prints as transparent
- **Keyboard shortcuts:** Alt+Shift+D date, Alt+Shift+T time, Alt+Shift+P page number (like in Word)
- **Autocomplete** with import and export
- **Spell check and rhymes** – work with dictionary files in `Data\DAW Page\Dictionaries` (dictionaries are not included); several languages and your own word list. The red wavy underline never appears in print or any export.
- **.dapa project files**
- Always opens with an empty page
- **Welcome screen** on the first start – choose Free / A4 / A4 Paper, the INFO bar and the floating toolbars (open it again in Settings → Help)
- **Right-click → New → DAW Page document** in Windows Explorer (after the .dapa file association is set up in Settings)
- Custom colours, with favourites, a "reset to default" button and a "close" button
- Languages: English, German, Croatian
- Remembers the window size
- Middle-click any control to reset it to its default value
- Built-in update (About → Check for update)

<!-- Add or remove features here so they match the current version -->

---

## Download

👉 **[Download the latest version](../../releases/latest)**

There are three zips on the Releases page. Download the VST3 or the Standalone zip:

| Zip | Contains |
|---|---|
| `DAWPage_VST3.zip` | `DAW Page.vst3` (plugin), `Open SLS Plugins Folder`, `Open SLS Common VST3 Folder`, `DAWPage_Quick_User_Manual_0.2.0.pdf`, `README.txt`, `EULA.txt` |
| `DAWPage_Standalone.zip` | `DAW Page.exe` (program), `Open SLS Programs Folder`, `DAWPage_Quick_User_Manual_0.2.0.pdf`, `README.txt`, `EULA.txt` |
| `DAWPage.zip` | `DAW Page.vst3` and `DAW Page.exe` – used by the built-in update (you don't need to download it) |

**Download DAW Page only from the official GitHub page:**
https://github.com/spotlight-software/daw-page/releases
Copies from other websites may be changed or unsafe.

---

## Installation – VST3 plugin

1. Copy `DAW Page.vst3` to a folder of your choice.
   The plugin can live in any folder. SpotLight Software recommends:
   ```
   Documents\SpotLight Software\Plugins
   ```
   or the standard VST3 folder, which DAWs scan automatically:
   ```
   C:\Program Files\Common Files\VST3\SpotLight Software
   ```
2. If the plugin is not in the standard VST3 folder, add your folder to the list of VST3 folders your DAW scans (usually in the DAW's plugin settings).
   - *Example, FL Studio:* Options → Manage plugins → Plugin search paths → add the folder
3. Rescan your plugins in your DAW.
   - *Example, FL Studio:* Options → Manage plugins → Find installed plugins

### Shortcuts to the plugin folders

The VST3 zip includes two shortcuts that take you straight to the right folder. If the folder does not exist yet, the shortcut creates it first and then opens it.

| Shortcut | Opens |
|---|---|
| **Open SLS Plugins Folder** | `Documents\SpotLight Software\Plugins` |
| **Open SLS Common VST3 Folder** | `C:\Program Files\Common Files\VST3\SpotLight Software` |

- ⚠️ **The shortcuts only open the folder. They do not copy the plugin.** Copy `DAW Page.vst3` into the opened folder yourself.
- **Open SLS Plugins Folder** always finds your Documents folder, even if you moved it to another drive.
- **Open SLS Common VST3 Folder** needs administrator rights, because it creates a folder inside Program Files. Windows will ask for permission. Click **Yes**.

---

## Installation – Standalone

DAW Page Standalone is **portable** – no installation needed. Copy `DAW Page.exe` to any folder and start it.

SpotLight Software recommends:
```
Documents\SpotLight Software\Programs
```

The Standalone zip includes the shortcut **Open SLS Programs Folder**. It opens `Documents\SpotLight Software\Programs` (and creates the folder if it does not exist yet). It only opens the folder – copy `DAW Page.exe` into it yourself.

**From a USB stick:** when you start DAW Page from a USB stick or another removable drive, it notices this and keeps everything next to the program, in `SpotLight Software\` on that drive.

**Antivirus check on first start:** when you start a new version for the first time, your antivirus or Windows SmartScreen may check the program before it opens. This can take a few seconds up to a minute, and nothing seems to happen meanwhile. Please wait and start the program only once, otherwise several copies may open after the check. DAW Page was tested with **Avast Free Antivirus**.

If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.

---

## Requirements

- Windows 10 / 11 (64-bit)
- For the plugin: a DAW that supports VST3 plugins (tested in FL Studio 26)

---

## Files and folders

DAW Page saves everything in your Documents folder:
```
Documents\SpotLight Software\
```
- `Settings\dawpage.sett` – settings for DAW Page
- `Settings\yourglobal.sett` – shared settings for all SpotLight Software programs and plugins (colour favourites)
- `Data\DAW Page\` – dictionaries, autocomplete and other data

The plugin and the Standalone share these settings. New versions read your settings from there, so you keep them after updating.

---

## Privacy

DAW Page **does not collect or send any personal data**.

- No tracking, no analytics, no ads.
- No registration, account or email address needed.
- No strings attached. You don't have to follow any social media accounts or sign up for anything to download and use DAW Page. Free means free!
- All settings and data are stored only on your computer.
- DAW Page connects to the internet only when you click:
  - **Check for update** (in the About window): it connects to GitHub only to read the latest version number. No data about you or your computer is sent.
  - **Update**: the built-in SLS Updater downloads the new version from GitHub, checks it, and replaces the old version in the same folder.
  - **links in the About window** (GitHub, Issues, Donate): they open in your web browser.

When you visit GitHub or PayPal, their own privacy policies apply.

---

## Bugs and ideas

Found a bug or have an idea? Open an **[Issue](../../issues)**.
Please include your Windows version, your DAW and its version, whether you use the plugin or the Standalone, and the steps that cause the problem.

---

## Support the project

DAW Page is free and will always be free. It is developed by one person in their free time. If DAW Page helps you, every donation, big or small, means a lot. It helps me spend more time on new features, bug fixes and new plugins.

☕ **[Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=E8V3KSJP5SGVW)**

Thank you to everyone who supports the project! ❤️

---

## License

DAW Page is **freeware**: free to use and free to share (original, unmodified, with the EULA). You may **not** sell, modify or repack it. See [EULA.md](EULA.md) for the full terms.

VST is a registered trademark of Steinberg Media Technologies GmbH.

© 2026 SpotLight Software. All rights reserved.
