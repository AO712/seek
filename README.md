<img width="1052" height="521" alt="seek" src="https://github.com/user-attachments/assets/52a44bd1-112a-4d6a-aa2d-232275edf30f" />

# Seek

Search-first file explorer for Windows 11. One 0.5 MB exe, no installer, no runtime.

## Run
Double-click `Seek.exe`. Press **Ctrl+Shift+E** once for instant NTFS indexing (one UAC prompt; after that it starts without prompts).
To undo: `schtasks /delete /tn Seek /f`

## Search
`words`  `"exact phrase"`  `-exclude`  `ext:pdf,docx`  `in:projects`  `type:folder`
`size:>50mb`  `size:1mb..5mb`  `modified:today|week|3d|2024-05`  (size/date need a word, ext: or in: to narrow first)
Paths autocomplete: `C:\Users\`, `~\Desktop`, Tab to complete.

## Keys
Enter open · Ctrl+Enter show in folder · Esc clear/home · Backspace up · Alt+Left back · F2 rename · Del delete
Ctrl+C/X/V files · Ctrl+Shift+N new folder · Ctrl+P pin · Ctrl+H hidden files · Ctrl+L focus search

## Files it writes
`%LOCALAPPDATA%\Seek\` index.bin (cache), index.log (what the indexer decided), freq.txt (open history)
`%APPDATA%\Seek\pins.txt`

## Build
`build.bat` (MinGW-w64). To regenerate icons/logos from `logo_source\`: `python make_assets.py` (needs Pillow, numpy).

## Tests
`tests\selftest.inc` is a fake NTFS volume + change journal that drives the real admin-mode code
(compile with `-DSEEK_SELFTEST`, run under Wine). Scenarios: normal, `SEEK_FT_MODE=break`, `SEEK_FT_MODE=journalfail`.

## Phase 1 progress (navigation tabs)
This build adds up to 12 independent navigation tabs. Each tab retains its folder or search query while switching. Use **Ctrl+T** for a new Home tab, **Ctrl+W** to close the active tab, and **Ctrl+Tab / Ctrl+Shift+Tab** to cycle tabs. Tabs can also be selected from the strip at the top of the window; the **+** opens a new tab.

## Native shell icons and drag-and-drop
The file list, search results, pinned locations, and recent items now use Windows shell icons selected by file extension/type. Icons are fetched through `SHGetFileInfoW` with `SHGFI_USEFILEATTRIBUTES` and cached, avoiding per-row shell lookups during normal repaint.

When browsing a folder, files and folders can be dropped from Windows Explorer onto Seek. The default operation is **copy**; hold **Shift** while dropping to **move**. Existing destination-name collisions are resolved with the shell's rename-on-collision behavior. Drops are accepted only while a folder is open; navigate to the destination folder before dropping.

The current drag-and-drop implementation covers drops into Seek. Dragging items out of Seek as a shell drag source is not implemented in this increment.
