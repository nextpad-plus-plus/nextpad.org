---
title: "Nextpad++ version 1.1.4 Release"
date: 2026-12-09
description: Nextpad++ version 1.1.4 Release notes for macOS and Linux. Drag tabs out into their own windows and back. Big files scroll like small ones and round of everyday fixes.
tags: [nextpad++, version 1.1.4, macos, linux, tabs, performance]
---

![hero](npp_v1.1.4_updates/macos-logo.webp)

# Nextpad++ v1.1.4 — Release Notes

Successor to **v1.1.3** (November 13th, 2026). As usual, **macOS and Linux versions stay in sync from one set of release notes**. Everything below applies to both platforms unless it says otherwise. Linux version 1.1.4 will be available in a week for ARM, AMD64, 32bit, Flatpak and also in Ubuntu SnapStore. 

After the Device Sync cycle this one is shorter, but it carries two things - tabs you can drag, and more snappiness when working with large files.

**Upcoming version 1.1.5 will carry a lot of plugins.** 

---

# Draggable Tabs

You could always split the view and clone a document, but the tabs themselves stayed glued to their window.

**Drag a tab out of the tab bar and it becomes its own window.** Drag a tab onto another window's tab bar and it moves there and a small colored marker shows exactly where it will land. Works between split views too in both directions. Change your mind mid-drag, Press Esc, or just drag back into the tab bar, and nothing happens.

Everything about the document travels with it: unsaved changes, undo history, encoding, bookmarks, its pinned state, even its tab color. Close the last tab of a secondary window and the window folds away quietly. The main window always stays.


![device-sync-continue](npp_v1.1.4_updates/tab-dragging.webp) *Drag Tab into an axisting or out into a new window*

One deliberate rule: **cloned tabs don't move**. A clone exists to sit next to its sibling, so its menu items stay dimmed and a drag just reorders it. Dragging windows around is for documents, and documents handle it fully.

---

# Smoother scrolling for large files

This is the release where a 400 MB log file stops feeling like a 400 MB log file.

Adrian Curtin profiled why scrolling big, column-heavy files (CSVs, logs, exported data) dropped frames, and the answer was that the editor kept redoing work it had already done — remeasuring text it had measured, repainting backgrounds piece by piece, and relaying out the whole view on ticks where nothing had changed. All of that is fixed at the engine level.

What you'll actually notice:

- **Scrolling a huge file is more fluid** — trackpad, Page Down, held arrow keys. On my test file the same scroll now costs about a quarter of the CPU it used to.
- **Word wrap is faster on big files.** Moving the caret in a wrapped multi-megabyte file is instant now.
- **Mark All and friends got quicker on large documents**, since highlighting no longer triggers hidden full-document relayouts.

None of this changes how anything looks — the same pixels, drawn far fewer times.

---

# A small card, when there's plugin updates or iOS news

Nextpad++ has no accounts and no telemetry, and that will never change. But sometimes there is something worth telling you, may be a plugin got an update etc. and until now the only channel was you happening to visit Plugins Admin Updates tab or Nextpad++ version update notification card.

The same corner now hosts a news card and **plugin updates reminder**: when your installed plugins happen to have updates waiting in the catalog, a card counts them and takes you straight to Plugins Admin.

---

# Device Sync

New in 1.1.3, Device Sync had one blind spot that this release's tab freedom would have made worse: **Continue from… only looked at your main window.** If the tab you wanted was sitting in a second window or another split, it could offer you a duplicate of something you already had open. Now every window counts, wherever the tab lives — fitting, since tabs just learned to live anywhere.

---

# The everyday file

**Closing a background tab no longer yanks you away from the one you're reading.** Middle-click or X a tab in the background and your current tab stays current.

**Reopen a closed tab with Cmd+Shift+T.** File → Restore Recent Closed File brings back what you just closed.

**Session restore remembers your selection mode.** Quit mid-column-selection and the restored session picks the same mode back up. 

**Find in Files stopped silently skipping files.** such as BOM UTF-16 files without a byte-order mark being passed over.

**The read-only flag survives reloads.** Mark a tab read-only, have the file change on disk, reload flag sticks now.

**New documents can start in your language of choice.** Preferences → New Document lets you pick a default language for any new files you create.

**The search results panel follows your editor font.** Pick a font you like for code and the results list uses it too.

**The status bar stays put when you zoom — unless you liked it growing.** 1.1.3 made the status bar scale with editor zoom; enough of you preferred it calm that it's now a preference, off by default.

**Function List opens faster.** The parser definitions are now compiled by the same Boost engine as search and noticeable on first open with large source files.

**Localization fixes.** A couple of long-standing collisions got fixed (the words "Default" and "OK" fighting over translations between dialogs) are pinned down too. As always: if your language shows something odd, one screenshot in an issue is enough.

---

# Thanks to our sponsors and contributors

Some of you sponsor the project on GitHub, some send via Stripe or PayPal, and some of you got the iOS app. Every one of those notifications reaches me, and I don’t take a single one for granted. Your support keeps the macOS and Linux versions free and allows me to work on more things and push forward. Thank you.

Nextpad++ project github sponsors:

![hero](npp_v1.1.4_updates/github-sponsors.webp)


I want to thank **Adrian Curtin** for the tab tear-off concept and the entire large-file performance series are his, and three of the everyday fixes above are his pull requests. **chocholom** contributed the Function List speedup. And everyone who filed the issues behind the fixes above: the trackers work. https://github.com/nextpad-plus-plus/nextpad-plus-plus-macos/issues for the Mac, https://github.com/nextpad-plus-plus/nextpad-plus-plus-linux/issues for Linux.

---

# Compatibility

**macOS**

- **Deployment target: macOS 11.0+ (Big Sur)**, universal binary (Apple Silicon + Intel), tested through macOS Golden Gate 27.2.
- **macOS Tahoe (26)**: Liquid Glass remains opt-in; Classic stays the default.

**Linux**

Version 1.1.4 to match macOS will follow in a week, as with 1.1.3. I added Flatpak packaging, likely with AppImage to follow specifically for some immutable versions of Linux like Bazzite.

**iOS / iPadOS**

The iOS app continues on its own release rhythm in the App Store and will catch up to its macOS sibling full parity very soon.

**All platforms**

- **Plugins**: fully backward-compatible and everything built for 1.1.x should keep working unchanged. In fact, all plugins now check min Nextpad++ version.

- **Saved settings** are read unchanged; nothing to migrate. If you've customized the tab right-click menu file by hand, the two new Move items won't appear in your copy until you add them — the example file in the app bundle shows the two lines to borrow.
- **`npp` terminal editor**: still 0.9.1, unchanged this cycle. 

---

*Nextpad++ is the full parity native port of Notepad++ built fresh on Scintilla and Lexilla, in Objective-C++ on the Mac, in C on GTK 4 for Linux, and on iPhone and iPad — with everything each platform expects: full menu bar, native Find/Replace, dark mode, 137 UI languages, and a curated plugin catalog.*
