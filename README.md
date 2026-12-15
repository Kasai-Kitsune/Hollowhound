# Hollowhound

A local, browser-based tool that scans the folders you pick, finds every empty file and hollow folder inside them, and lets you review and delete them. Nothing is uploaded anywhere. It all runs in your browser against the folders you grant.

## Files

- `index.html` — landing page, links to the scanner
- `scanner.html` — the tool (folder list, scan, review, export, delete)
- `logo.png` — app icon

## How to use it

1. Open `scanner.html` and press **Add folder**. Pick one folder.
2. Press **Add folder** again for each other folder you want in the same sweep. Up to 12.
3. Press **Scan**. One pass covers every ticked folder. The result list shows the path of each item and, when you sweep more than one folder, its root.
4. Review the list. Use the filter, open the CSV export, tick only what you are sure about.
5. Press **Delete selected** or **Wipe all safe**, read the warning, confirm.

The folder list is saved in this browser (IndexedDB). On a later visit the names are still there. The browser may ask for permission again with one **Reconnect** click per folder. The folder contents are never copied or uploaded.

## Why it cannot scan the whole device at once

This is a browser security rule, not a missing feature. The tool uses the File System Access API (`showDirectoryPicker`). That API gives one folder tree per pick, chosen by you, with an explicit permission step. There is no call for "the device root" or "every user folder". Every browser that implements the API works this way, and no web page can change it.

So:

- You pick each folder yourself, once per folder.
- **Downloads and DCIM are two picks.** Both can be in the same sweep and both are remembered. This is the closest the API allows to "scan everything".
- On Android, the system document picker adds its own boundary. Some folders (for example a protected `Download` tree in a wrapped app) cannot be reached at all.
- The page must be on `https` or `localhost`. GitHub Pages provides `https`.

## Android app (APK) 🟢

This exists specifically to fix that previously listed limitation. An APK file is included so you can install the tool as an app. The app can be granted full file access, so it can scan and sweep internal storage in one go instead of you adding each folder by hand.

The APK version uses different logos than the GitHub version. That is intentional and not a problem. The hosted pages on GitHub cannot do this.

## What it does

- **Multi-folder sweep** — scan several saved folders in one run, with one combined result list.
- **Saved folders** — handles are kept in IndexedDB, not in the cloud. Re-grant with one click after a restart.
- **Two-pass scan** — index, then walk, so the percentage is real. **Fast mode** skips the index pass on very large trees.
- **Cancel** — the Stop button keeps the partial list. Nothing is deleted.
- **Review tools** — filter by name or path, chunked lists that stay fast with tens of thousands of hits, and a CSV export you can open before you delete anything.
- **Empty folders** are split into *already empty* and *becomes empty* (it only holds empty files, so it empties after cleanup).
- **Protected placeholders** — `.gitkeep`, `.keep`, `.nomedia`, `.nojekyll`, `.localized`, `__init__.py`, `py.typed`, `.env*`, `.git`/`node_modules`/`.svn`/`.hg` trees and more. They are excluded from *Wipe all* and unchecked by default.
- **Your own protect list** — add names (or `*.ext` patterns) that must never be offered as safe.
- **Delete check** — folders are removed with a plain (non-recursive) delete. If anything is still inside at that moment, the filesystem refuses and the tool marks the folder as kept. Before a file is removed it is read again; if it now has content, it is kept and marked.

## ⚠️ Use this carefully

This tool permanently deletes files and folders. There is no recycle bin, no undo, no trash folder. `removeEntry` in the File System Access API is a hard delete.

- A folder is removed only if it is empty at that moment. If a file, a placeholder, or an unchecked item is still inside, the folder stays and gets a tag. Nothing inside a folder is erased for you.
- The protected list knows common conventions only. It cannot know what *your* project or app relies on. Use the extra protect field for anything custom.
- An empty file that looks like junk today may be a sentinel, lock flag, build marker, or a file a script checks for later. When in doubt, leave it unticked.
- Deleting empty files can make their parent folder empty. **Re-scan** before the next pass.
- The file check compares size, not content. It stops the obvious stale-list accident; it is not a backup. A file that keeps the same size but changes content is still removed if you ask for it.
- **Wipe all** works on the whole safe list and ignores your ticks. The confirm box says how many unticked items it will include.

## Browser support

| Browser | Folder access |
| --- | --- |
| Chrome / Edge on desktop | Yes, 86+ (read-write mode 105+) |
| Chrome on Android | Yes, 132+ |
| Chromium apps / WebView | Only if the app ships API 132+ **and** forwards the directory-picker callback. Many Android wrappers do not, so the picker can fail even on a new engine |
| Samsung Internet | Yes, 29+ |
| Firefox, Safari, iOS | No picker. They implement only the private OPFS part. |

The persistent "allow on every visit" permission helps on desktop Chrome 122+. On Android the permission prompt can return after a restart, so keep the folder list and use Reconnect.

## Common-sense "don't delete this" notes

- Anything inside `.git`, `node_modules`, `.svn`, `.hg` — the tool already skips these trees.
- Empty files that are feature flags, markers, or config for an app or build system.
- Empty folders a program expects to exist even when unused. Some apps break when a required-but-empty folder disappears, because they check for the folder itself.
- Anything you did not create and do not recognise. Empty is not the same as pointless.
