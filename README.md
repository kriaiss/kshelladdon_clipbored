<div align="center">
    <pre>
          .__  .__       ___.                              .___
      ____|  | |__|_____ \_ |__   ___________  ____      __| _/
    _/ ___|  | |  \____ \ | __ \ /  _ \_  __ \/ __ \    / __ | 
    \  \__|  |_|  |  |_> >| \_\ (  <_> )  | \/\  ___/  / /_/ | 
     \___  >____/__|   __/ |___  /\____/|__|    \___  > \____ | 
         \/        |__|        \/                   \/       \/ 
    </pre>
</div>
<p align="center">
    Clipboard history tab for kshell.
</p>
<p align="center">
    <img src="https://img.shields.io/badge/python-3.9+-blue?style=flat-square" alt="Python">
    <img src="https://img.shields.io/badge/platform-macOS-lightgrey?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/ktools-2.0.0+-brightgreen?style=flat-square" alt="ktools">
</p>

⠀

## What is clipbored?

`clipbored` (`kshelladdon_clipbored`) tracks copied text snippets during your session and displays a searchable history list inside the **clipbored** tab in `kshell`.

## Screenshots section

<div align="center">
<table>
  <tr>
    <td align="center"><b>Light Mode</b><br><img src="clipbored_light.png" alt="Light Mode" width="420"></td>
    <td align="center"><b>Dark Mode</b><br><img src="clipbored_dark.png" alt="Dark Mode" width="420"></td>
  </tr>
</table>
</div>

## Features
* **Session Clipboard History**: Stores up to 100 unique copied text entries during your session without duplicates.
* **Live Search**: Filter saved snippets as you type.
* **Copy & Remove**: Click **copy** to place a snippet back on your clipboard and close `kshell`, or **remove** to delete an entry from history.

⠀

## How to Use (For Users)

1. Install and enable **kshell** first via **repository manager** (or **import plugins**).
2. Install **kshelladdon_clipbored** from **repository manager** (or `kshelladdon_clipbored.zip`).
3. Press `⌘Space` to open `kshell` and switch to the **clipbored** tab.
4. Type to search saved snippets, click **copy** to reuse an entry, or click **remove** to delete it.

⠀

---

## For Developers

### 1. Architecture & Implementation
* **Host Integration (`kshell`)**: Polls `kshell.shell` every `200 ms` via `QTimer.singleShot` and calls `register_tab("clipboard", "clipbored", self.widget)`.
* **Change-Count Polling**: `ClipboardTab` runs an `800 ms` `QTimer` (`sync_clip`) checking `AppKit.NSPasteboard.generalPasteboard().changeCount()` before reading `QApplication.clipboard().text()`.
* **Bounded Ring History**: Uses `collections.deque(maxlen=100)`, deduplicates trimmed non-empty strings, skips payloads exceeding `100,000` characters, and truncates single-line previews at `65` characters.
* **Visibility-Gated UI Rebuild**: Rebuilds card widgets in `refresh_list()` on background clipboard updates only when `self.isVisible()` is true and the search box is empty.
* **Actions**: `copy_and_hide()` updates clipboard + `_last_change_count`, promotes the item to index `0`, and closes `kshell` via `win.ktools.toggle_plugin("kshell")`. `remove_item()` deletes from history and replaces active clipboard text with the next entry (or `""`).

### 2. Configuration, Dependencies & Hooks
* **Config / `preserve`**: None (`preserve: []`; in-memory session history only).
* **Dependencies**: None (`dependencies: []`).
* **Settings, Hotkeys & Tray Actions**: None (`settings: []`, `hotkeys: {}`, `get_actions()` returns `[]`).
* **`kshell` Tab & Lifecycle Hooks**:
  * `ClipboardTab.input` (`QLineEdit`) enables `kshell` auto-focus on show.
  * `reset_search()` clears `self.input` when `kshell` hides.
  * `update_display()` (also triggered by `Plugin.update_theme()`) refreshes card list and button QSS (`ClipCopyBtn`, `ClipRemoveBtn`) via `AppleInterfaceStyle`.
  * `unload()` calls `widget.cleanup()` (stops `800 ms` `self.timer`), calls `kshell_plugin.shell.unregister_tab("clipboard")`, and calls `self.widget.deleteLater()`.
