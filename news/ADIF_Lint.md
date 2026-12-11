---
title: "ADIF Lint for Nextpad++"
date: 2026-12-09
description: ADIF Lint turns Nextpad++ into a logbook workbench for amateur radio. It checks ADIF 3.1.8 logs as you type and repairs them, and it adds what you need around a log: logging contacts, POTA, WWFF and SOTA activations, spots, QSOs captured from WSJT-X and N1MM, an operating map of your log and of who's on the air now.
tags: [nextpad++, ADIF Lint, macos]
---

# ADIF Lint for Nextpad++ (macOS)

*Most plugins add a feature to the editor. This one turns the editor into something you can sit and watch.*

*Amateur radio operators keep a logbook: a plain text file listing every station they have ever talked to, where it was and when. ADIF Lint starts modestly, checking that file for mistakes as you type, the way an editor checks code. But it doesn't stop there. It listens to the networks where operators around the world report who is transmitting right now, and it draws all of it on a globe you spin with your mouse. Every contact you have ever made sits at its real place on Earth. Stations on the air at this very minute light up as they are reported. You can watch where it is day and where it is night, how the sun is behaving, even where the northern lights are expected — all live, all updating on its own, all inside a text editor.*

**ADIF Lint is genuinely useful to radio amateurs and I added it to the news because I have never seen a plugin take a text editor this far.**



**ADIF Lint** turns [Nextpad++](https://nextpad.org) into a logbook workbench for amateur
radio. It checks [ADIF 3.1.8](https://www.adif.org/318/ADIF_318.htm) logs (`.adi`,
`.adif`) as you type and repairs them, and it adds what you need around a log: logging
contacts, POTA, WWFF and SOTA activations, spots, QSOs captured from WSJT-X and N1MM, an
operating map of your log and of who's on the air now, and QSL sync with LoTW, QRZ.com, Club
Log and eQSL.

![The Map: a globe centred on your station, each contact at its own place with a line to it, coloured by band in PSKReporter's colours](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/map-globe.png)

*The Map: a globe you turn by dragging, each contact at its own place, coloured by band.*

## Highlights

- **Catches what breaks a log, and fixes it.** Every field is written `<NAME:LENGTH>data`,
  so changing `W1AW` to `W1AW/P` without changing `4` to `6` silently truncates the call,
  and most programs never say. ADIF Lint marks that, and every other ADIF 3.1.8 rule, as you
  type, or those of any ADIF version back to 3.0.2 when your logs must suit an older program.
  **Check Log** repairs what it can in one undo step. ADIF's own 6,202-QSO test file lints
  clean.
- **Logs contacts fast.** **New QSO** carries your station's fields over, looks the call up
  (offline country data, QRZ.com or HamQTH), warns of duplicates by POTA's park-to-park
  rule, and handles contests and Field Day. **QSO Details** says who you are working and why
  the contact is worth having.
- **An Operating Console you arrange.** New QSO, the Map, the Log Table, the spots, QSO Details,
  the Contact Map, Operating Aids and Clocks in one window: split any frame in two, put panels
  side by side or one above the other, tab them, or drag them beside each other. Thirteen
  built-in layouts to start from, each keeping your changes until you reset it, and your own
  saved under a name.
- **Makes activations easy.** **Start Activation** for POTA, WWFF or SOTA names the log the
  way the program asks, writes the activation's fields into every QSO, counts toward the
  goal ("US-7929 today: 8 of 10"), and exports the files each program wants.
- **Spots from everywhere.** POTA, WWFF and dozens more programs through Spothole, with
  parks you haven't worked marked NEW; double-click one to log it. On the Map, the stations
  spotted now from Spothole, a DX cluster you log in to with your callsign, and
  PSKReporter's reception reports of your callsign or around your grid square.
- **Captures QSOs from your other programs.** **Monitor** adds what WSJT-X, JTDX, JS8Call,
  N1MM Logger+, GridTracker and other loggers log, as they log it. It only listens.
- **An operating map.** **History** maps what your log reached: the squares, countries, US
  states and counties, CQ and ITU zones, POTA parks and IOTA groups you worked, with your
  progress toward DXCC, WAS, WAZ and VUCC. **Live**, **DX Chase** and **POTA** show the
  stations spotted now and which your log needs (DX Chase only DX, outside your own country;
  POTA parks light blue until you've hunted them), each spot in the order you work it, with
  Next Opportunity (⌘G), a watch list, filters for the stations spotted and who heard them
  (PSKReporter's "who hears me" too), Band conditions, space
  weather from NOAA, the aurora and the NCDXF beacons. A globe or a flat map, offline, with
  terrain, country flags and OpenStreetMap streets for the regions you download; filter by
  band, mode, date, confirmation and place; colour by band in PSKReporter's colours, mode,
  confirmation, count or year, with a palette tested for colour blindness and a red one for
  night use.
- **Keeps QSL services in sync.** Import your QSOs and confirmations from LoTW, QRZ.com
  Logbook and eQSL; upload to QRZ.com Logbook, LoTW (TQSL), Club Log, eQSL, World Radio
  League, HRDLog.net and HamQTH. Every window
  lists exactly what would be sent or changed, and nothing happens until you say so.
- **Edits the whole log safely.** A **Log Table** that edits like a spreadsheet, **Bulk
  Edit**, **Time Shift**, **Remove Duplicates** and **Compare and Merge Logs**, each
  previewed, each one undo step.
- **Private.** Accounts live in your macOS Keychain, every request is HTTPS and only when
  you ask, and there is no telemetry.

![The Operating Console on a sample log: the Map over the Log Table, New QSO, QSO Details and the Clocks beside them](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/operating-console.png)

*The Operating Console: the Map over the Log Table, New QSO with QSO Details and the Clocks split in under it.*

ADIF Lint is free software under the [GNU GPL v3](LICENSE). It is an independent project,
not affiliated with or endorsed by the Nextpad++ or Notepad++ projects.

## Screenshots

![Check Log listing errors, warnings and notes, each with a repair, ticked to repair together](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/check-log.png)

*Check Log: every problem with its repair*

![Log Table with 257 sample QSOs, sortable and editable](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/log-table.png)

*Log Table: a spreadsheet over the log*

![POTA spots with the park names, and NEW for parks not yet worked](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/spots.png)

*Spots: parks not in your logs in green*

![Monitor listening on its ports, listing the QSOs that arrived and where each went](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/monitor.png)

*Monitor: QSOs from WSJT-X, N1MM and loggers*

![New QSO with the call looked up in the country data: DXCC, country, zones and continent filled in](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/new-qso-lookup.png)

*New QSO: the lookup fills the fields*

![QSL Sync listing QRZ.com Logbook, LoTW, Club Log and eQSL with QSOs to upload, uploaded and confirmed](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/qsl-sync.png)

![Activation Tracker: a POTA park-day with 10 QSOs, activated](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/activation-tracker.png)

*QSL Sync, and the Activation Tracker*

![Equal Earth world map with worked squares coloured by band and CQ zones numbered](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/map-zones.png)

*Map: worked squares and CQ zones*

![Europe with country outlines and names, and a pin at each contact](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/map-europe.png)

*Map: countries and contacts*

![QSO Details for DL2XYZ: a new mode for Germany on 20m, the lookup's country, grid, distance and local time](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/qso-details.png)

*QSO Details: who, and why it's worth it*

![The Clocks panel: UTC, local time, Chicago, London and Tokyo](https://raw.githubusercontent.com/nextpad-plus-plus-plugins/ADIFLint.macos/main/docs/images/clocks.png)

*Clocks: UTC, local time and the cities you choose*

*Screenshots from the test suite, with sample data.*

## Features

**Checking and repairing**
- Problems marked as you type against the ADIF 3.1.8 specification, or an older one chosen in
  Settings (3.0.2 to 3.1.7; fields and values that came later are marked with the version
  that brought them): data lengths,
  structure, field names, data types, enumerations (BAND, MODE and SUBMODE, QSL statuses,
  STATE for the DXCC entity…), FREQ against BAND, user-defined and `APP_` fields. Hover a
  mark to read why. Every rule is listed in [ADIF conformance](docs/ADIF_CONFORMANCE.md).
- **Check Log** lists every problem with its repair, and repairs the ones you tick in one
  undo step: MODE `USB` or `FT4` (becomes MODE SSB, SUBMODE USB), dates and times typed as
  `2026-10-06` and `22:30`, FREQ in kHz, BAND missing or not matching FREQ, TX_PWR written
  `30W`, lowercase calls and states, a satellite QSO without `PROP_MODE SAT`, a POTA record
  without STATION_CALLSIGN, a repeated field, a missing final `<EOR>`, retired codes.
- **Fix Lengths** corrects every wrong `<FIELD:LENGTH>` in one undo step.
- Syntax colouring, **Reformat** (one record or one field per line, data untouched),
  autocomplete of field names and values with automatic lengths, and a docked **Record
  Panel** for the record at the caret, whose top line sums up the log (problems, QSOs
  waiting to upload, today's activation).

**Logging and activations**
- **New QSO**: your station's fields carried over (or a **station profile**), UTC date and
  time, live checks, duplicate warnings, and a callsign lookup whose facts (distance and
  bearing, local time, what your logs say about the park, LoTW users) show in **QSO Details**,
  with why the contact is worth having.
- **The Operating Console**: the panels you operate with in one window: New QSO, the Map, the
  Log Table, the spots, QSO Details, the **Contact Map** (both stations, and the spot's card),
  **Operating Aids** and **Clocks** (UTC, local time and any city's). Split a frame's region in
  two, arrange frames side by side or one above the other, move one to an edge, tab panels, or
  drag a frame beside another; thirteen built-in layouts keep your changes until **Reset
  Layout**, and **Save Layout As** keeps your own.
- **Contests and Field Day**: ARRL Field Day, Winter Field Day or serial numbers, with the
  exchange asked for, duplicates warned by the contest's rule, and Cabrillo.
- **Start Activation** and the **Activation Tracker** for POTA, WWFF and SOTA, each with
  its own rule, and **Export Activation Logs** with each program's file names.
- **Spots** from POTA, WWFF and, through [Spothole](https://spothole.app), GMA, WWBOTA,
  IOTA, castles, lighthouses and dozens more.
- **Monitor**: QSOs from WSJT-X, JTDX, JS8Call, N1MM Logger+, GridTracker (to DXKeeper,
  HRD, N1MM or Log4OM) or any program that sends ADIF over UDP go to the log you choose:
  into the open log, into the file when it's closed, or queued while it's in another tab.
  It can also watch WSJT-X's log file.

**Log tools**
- **Log Table**: sort, filter, type into cells, copy and paste with Numbers or Excel, fill
  down, add and delete rows, add or remove a field as a column.
- **Bulk Edit** (set, replace, change case, remove, rename; filter by 12 kinds of match),
  **Time Shift** (local time to UTC, daylight saving included), **Sort and Organize**,
  **Remove Duplicates** and **Compare and Merge Logs**, each previewed before it changes
  anything.
- **Log Summary**, **Worked Before** across a folder of logs, **Import CSV**, **Export
  CSV**, **Export Cabrillo**, and **QSL labels** on Avery sheets.

**The Map**
- Four ways of working, each keeping its own layers, colours, list and Quick View:
  **History** (the log), **Live** (the stations spotted now and which your log needs),
  **DX Chase** (the DXCC entities and bands you need) and **POTA** (parks to hunt).
  **Quick Views** show one layer or kind of spot at a time, and **Save View** keeps your own.
- A **globe** you turn by dragging, or Equirectangular, Mercator or Equal Earth; zoom in
  for detail, or jump to a continent with **Region**; **Find** a call, grid, DXCC entity or
  park.
- Layers, each with **Worked** (what you worked), **All** (the whole layer) and **Labels**:
  **grid squares**, **countries** (DXCC), **US states**, **US counties**, **CQ zones**,
  **ITU zones**, **POTA** parks (a badge with a tree at each, as on POTA's map, or their
  outlines where you download them: OpenStreetMap, pota-map.info, and USGS's PAD-US for US
  parks; only your own state's or the places you choose, if you like) and **IOTA** groups,
  and **cities**. A state, county or zone counts by the QSO's own field, else by where the
  QSO was.
- **Contacts** at their exact place (LAT/LON or a 6-character grid, ignoring QRZ.com's
  placeholders), other programs' references, **lines to contacts** in their contacts'
  colours, and **distance rings**.
- **Filters** by band, mode, date, confirmation (by any service or one), DXCC need, spot age,
  source and program, **Only DX** (DX Chase's: not your own country's stations), and **More
  Filters** by place, distance, kind of record, the **stations spotted** and **who heard
  them**, or **who hears** a call (yours: PSKReporter's view); each a tag while it is on, and
  **Clear** says how many are on.
- A **list under the map** of the QSOs you click, the contacts, POTA parks or spots in view,
  the newest QSOs, Check Log's problems, or your DXCC progress by band and mode, with
  distance and bearing, search, pages, sorting and the columns you choose.
- A **selected panel** with what you clicked (its facts, why a spot matters, New QSO,
  Watch), and under it the situation (the log at a glance, the spots you need now, the sun
  at your station), **Awards** (DXCC, WAS, WAZ, VUCC, counts of counties, continents, IOTA
  groups and parks) and **Band conditions** (each band's spots near you).
- **Spots coloured by what they mean for your log**: a new DXCC, a new band or mode,
  worked or confirmed, with ring shapes that say it without colour; POTA activators by their
  park (light blue until you've hunted it, then green); the rings of the spot under the
  pointer turning. Each spot's information in the order you work it (what to tune, why, its
  park, how fresh, where to point), **Next Opportunity** (⌘G) through Chasing's ranked
  opportunities, and a **watch list** of calls, references and entities that puts them first
  and counts them under a bell.
- **Spots**: the stations spotted now, from Spothole, a DX cluster (telnet, logged in with
  your callsign) and PSKReporter (who heard you and what you heard, or what's heard around
  your grid square), in their band's colours and
  fading with age, with the stations that heard them and lines from them; labels with the
  mode, age and signal report; filtered by age, source and program as well as the Map's
  band, mode and places, and refreshed on request within each source's limits. Click one
  for who spotted it and whether it's in your log, then **Use in New QSO**.
- **Propagation**: **space weather** from NOAA SWPC (solar flux, K and A, X-rays and the
  NOAA scales, once you turn it on), the **aurora** forecast, the **NCDXF beacons** with the
  ones sending now picked out, a **heat map** of the spots, **day and night** and the
  **grey line**.
- **Map Detail**: OpenStreetMap's streets, buildings and place names for a state, a country
  or the area in view, downloaded once from Protomaps' build and drawn offline.
- **Map Style**: **Colour by** confirmation, band (PSKReporter's colours), mode, QSO
  count or year, with a legend; palettes include **Colour-blind safe** (tested under
  simulated colour blindness), **Light** for printing and **Night (red)**; **terrain**,
  **country flags**, large map text and hatching for what isn't confirmed. **Export PNG**
  saves what you see, **Copy Map** puts it on the clipboard, and **Focus Map** shows the map
  alone.

**Online services**
- **Import** your QSOs and confirmations from LoTW, QRZ.com Logbook or eQSL, after you
  review every change.
- **Enrich** missing fields from QRZ.com, HamQTH or offline country data.
- **QSL Sync** and **Upload** to QRZ.com Logbook, LoTW (through TQSL, with a pre-flight
  check against your Station Location, and the certificate each station profile signs
  with), Club Log, eQSL, World Radio League, HRDLog.net and HamQTH, keeping the ADIF upload-status
  fields up to date.

**Languages**
- Menus, windows and messages in English, Korean, French, German, Spanish and Japanese,
  following Nextpad++'s language or the one chosen in Settings. The translations are drafts
  by Claude, an AI, waiting for review by native speakers; corrections are welcome (each is a
  line in `data/lang/<code>.json`, keyed by the English).

**Command line**
- `adiflint` runs the same checks and log tools in a terminal.

Every window and option is described in the [user guide](docs/USER_GUIDE.md).

## Requirements

- macOS 11 or later, on Apple silicon or Intel (the plugin is universal).
- Nextpad++ for Mac 1.1.2 or later.
- Optional: TQSL for LoTW uploads, and accounts with the online services you use.

## Install

**From Plugins Admin.** ADIF Lint is in the Nextpad++ plugin store: **Plugins → Plugins
Admin**. The store builds, signs and notarizes each version from this repository's source
after its review, so a new version reaches it some time after its
[release](https://github.com/ssamjung2/Nextpad_plus_plus_ADIFLint/releases) here.

**From a release zip.** Releases up to 1.2.0 have an `ADIFLintvX.Y.Z.zip`: unzip it, move
the `ADIFLint` folder into `~/Library/Application Support/Nextpad++/plugins/`, and restart
Nextpad++. Those zips are ad-hoc signed, not notarized; if Nextpad++ won't load one after a
browser download, clear the download's quarantine flag:

```bash
xattr -dr com.apple.quarantine ~/Library/Application\ Support/Nextpad++/plugins/ADIFLint
```

Newer releases have no zip: install them from Plugins Admin, or build them from their tag.

**From source.** With the Xcode command-line tools and CMake 3.20 or later:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
```

```bash
cmake --build build -j
```

```bash
cmake --install build
```

The install step copies the plugin into the folder above. It writes a new file and renames
it into place, so it is safe while Nextpad++ is running; restart Nextpad++ to load it.

To uninstall, quit Nextpad++ and delete the `ADIFLint` folder.

## Getting started

1. Open an `.adi` file. Problems are marked within half a second; rest the mouse on a mark
   to read it.
2. **Plugins → ADIF Lint → Check Log…** lists every problem and repairs what it can;
   **Fix Field Lengths** repairs the data lengths.
3. **Start Logging** opens the Operating Console with New QSO. The first time, Settings asks for
   your callsign and grid.
4. **Map & Explorer…** shows the log on a world map; choose **Globe** in the
   projection pop-up and drag to turn it.
5. To use an online service, add your account in **Settings…** first.

The source repository has [`examples/try-me.adi`](examples/try-me.adi), with one of each
kind of mistake. The [user guide's Step by step](docs/USER_GUIDE.md#step-by-step) walks through
logging, arranging the console, chasing DX, hunting and activating parks, and seeing who hears
you.

## Menu

All commands are under **Plugins → ADIF Lint**. Nextpad++ ignores plugin default
shortcuts, so assign your own in Nextpad++'s **Edit → Shortcut Mapper…** (Plugin commands
tab); Settings suggests some. Logging and validation stay visible in the menu; editing, log
management, analysis, integrations and preferences open from compact submenus.

| Command | Does |
|---|---|
| **Logging & Operating** | |
| Start Logging | Open the Operating Console: New QSO (with UTC and local clocks), the Map in Live (last 5 minutes' spots, plain DX, 2.5×) and the Log Table (with New File and Open File) |
| Start Activation… | Opens the activation layout, then its setup panel for a POTA, WWFF or SOTA activation. Start opens the activation log with its station profile and fields ready; Finish checks and exports |
| Start Contest… | Opens the logging layout, then the Contest window: choose Field Day, serial numbers or a contest by its rules, give your exchange and Start; New QSO then asks for the exchange and warns of duplicates |
| New QSO… | Log one QSO in its own window, without the layout |
| Console Layout Options | Choose the Operating Console's arrangement and which frames it shows |
| **Map & Spots** | |
| Map & Explorer… | The interactive world map, with history, live spots, awards, filters, projections, overlays and export |
| Live Map… | The Map showing who is on the air now (Live; DX Chase or POTA if the Map is in one) |
| Spots & Hunting… | The spots as a list: POTA, WWFF and other programs' activators, to hunt and log |
| **Validate & Repair** | |
| Check Log… | Every problem in one list, with its repair; repair the ticked ones in one step |
| Next Problem / Previous Problem | Move between marks |
| Fix Field Lengths | Correct every data length |
| **Edit & Transform** *(submenu)* | |
| Bulk Edit… | Set, replace, remove or rename a field, or fill DISTANCE, with a preview |
| Shift QSO Times… | Convert times between UTC and a time zone, or shift by a fixed amount |
| Reformat Log → One Record per Line / One Field per Line | Re-lay the file without touching data |
| **Organize & Manage Logs** *(submenu)* | |
| Sort & Organize… | Sort the records (by date and time in one click, or by any fields), and put every record's fields in one order |
| Remove Duplicates… | Find QSOs logged twice and remove them after review |
| Compare and Merge Logs… | Compare with another log: add the QSOs only it has, copy the fields this log lacks |
| Import… | From LoTW, QRZ.com Logbook or eQSL (your QSOs and confirmations), a CSV file, or WSJT-X's log |
| Export… | Activation logs for POTA, WWFF or SOTA, CSV, a Cabrillo contest log, or QSL labels (PDF) |
| **Explore & Analyze** *(submenu)* | |
| Log Table… | The log as a spreadsheet: sort, filter, edit, copy and paste, add and delete rows and columns |
| Log Summary… | Counts by band, mode, day, entity and park; confirmations and uploads |
| Worked Before… | Search a folder of logs for a call |
| Activation Tracker… | Activations counted by each program's rule |
| **QSL & Integrations** *(submenu)* | |
| QSL Sync… | Each service at a glance; upload to QRZ.com Logbook, LoTW (TQSL), Club Log, eQSL, World Radio League, HRDLog.net or HamQTH (list what would be sent, upload when you say so, mark it uploaded) and download confirmations |
| Enrich Log… | Fill missing station details from QRZ.com or HamQTH, or DXCC, zones and continent from country data (offline) |
| Monitor External Applications… | Add the QSOs WSJT-X, JS8Call, N1MM Logger+, GridTracker and other programs log to a log you choose, as they log them |
| **Preferences & Appearance** *(submenu)* | |
| Settings… | Your station, editor options, language, offline mode, keyboard shortcuts, country data, LoTW users, POTA parks and their outlines, IOTA groups, Map Detail, spot sources, and accounts for the online services |
| Record Panel | Show or hide the docked record table |
| Check ADI Files While Typing | Problem marks as you type (on by default) |
| Offline Mode | No network requests at all, for off-grid operating (off by default) |
| Night Mode | Every ADIF Lint window red on black and the Map in its Night palette, to keep night vision (off by default) |
| **Help & About** | |
| About ADIF Lint… | Version, licence and links |

Import…, Export… and Enrich Log… open the window you used last; the popup at its top switches to
the others. QSL Sync opens each upload window. The toolbar gets buttons for New QSO, Log Table, Check Log and
Spots.

Every command that changes the log is one undo step, and nothing is saved until you save
the file.

## Privacy and network

ADIF Lint only goes online when you use a command that needs it, and every request uses
HTTPS, except a DX cluster's telnet connection (below). **Offline Mode** (in the menu, or Settings) stops every request below, TQSL and
links to web pages too, until you turn it off; Monitor still listens to the programs on
your Mac.

| Service | Address | When | What is sent |
|---|---|---|---|
| QRZ.com XML | `xmldata.qrz.com` | Enrich (QRZ.com); New QSO lookup set to QRZ.com; Test Sign-In | Your username and password (POST), then the calls looked up |
| HamQTH | `www.hamqth.com` | Enrich (HamQTH); New QSO lookup set to HamQTH; Upload (HamQTH); Test Sign-In | Your username and password, then the calls looked up or the QSOs you upload |
| HRDLog.net | `robot.hrdlog.net` | Upload (HRDLog.net) | Your callsign, upload code and the QSOs you upload |
| LoTW | `lotw.arrl.org` | Import (LoTW); Test Sign-In | Your username and password and the log's date range |
| QRZ.com Logbook | `logbook.qrz.com` | Upload and Import (QRZ.com Logbook); Test Sign-In | Your API key, the log's date range and the QSOs you upload |
| Club Log | `clublog.org` | Upload (Club Log) | Your email, Application Password, API key and the QSOs you upload |
| eQSL | `www.eqsl.cc` | Upload and Import (eQSL) | Your username and password, the log's date range and the QSOs you upload |
| World Radio League | `api.worldradioleague.com`, then the upload address it gives | Upload (World Radio League); Test Sign-In | Your API key (not to the upload address) and the QSOs you upload |
| POTA | `api.pota.app` | The Spots window (POTA), every minute while it is open | Nothing but the request |
| WWFF | `spots.wwff.co` | The Spots window (WWFF), every minute while it is open | Nothing but the request |
| Spothole | `spothole.app` | The Spots window (More programs), every 2 minutes while it is open | The programs asked for (never a login) |
| Spothole, for the Map | `spothole.app` | Map → Spots → Show, with Spothole ticked in Settings → Spots (it is at first): every 2 minutes while the Map is open | The programs asked for and the time of the last spot received (never a login) |
| A DX cluster | The node you choose in Settings → Spots (none at first) | Map → Spots → Show, with DX cluster ticked: one telnet connection while the Map is open | Your callsign as the login, then the commands you set; and, only when you log a QSO with New QSO's "The station, on the DX cluster" box ticked (off at first), a spot of the station you worked (unencrypted) |
| PSKReporter | `retrieve.pskreporter.info` | Map → Spots → Show, with PSKReporter ticked: no more than every 5 minutes while the Map is open | Your callsign, or your 4-character grid square (Around my grid square), and your email if you give one |
| Country files | `www.country-files.com` | Settings → Country Data → Update | Nothing but the request |
| LoTW user list | `lotw.arrl.org` | Settings → LoTW Users → Update, and weekly while it is on | Nothing but the request |
| POTA park list | `pota.app` | Settings → POTA Parks → Download | Nothing but the request |
| Park outlines: OpenStreetMap | `overpass-api.de` | Settings → POTA Parks → Park Outlines → Download | A query for the areas tagged with POTA references in the location's box |
| Park outlines: pota-map.info | `pota-map.info` | the same, for Austria, Czechia, Denmark, Germany, Luxembourg and Switzerland | Nothing but the request |
| Park outlines: PAD-US | `edits.nationalmap.gov` (USGS) | the same, for US locations | Queries for the units named like the location's parks |
| IOTA group list | `www.iota-world.org` | Settings → IOTA Groups → Download | Nothing but the request |
| Protomaps build list | `build-metadata.protomaps.dev` | Settings → Map Detail → Check Size | Nothing but the request |
| Protomaps build | `build.protomaps.com` | Settings → Map Detail: Check Size (the region's index), Download (its tiles) | The byte ranges asked for |
| NOAA SWPC space weather | `services.swpc.noaa.gov` | Map → Space weather, once you tick Get space weather from NOAA SWPC, and Map → Aurora: every 15 minutes while the Map is open | Nothing but the request |

- **Credentials** are stored only in your macOS Keychain ("ADIF Lint: …" items), never in
  a file, and a saved password is never shown again. HamQTH's sign-in, LoTW's report API
  and eQSL's DownloadInBox take the login in the HTTPS address, as those services document
  it.
- **TQSL** runs on your Mac for LoTW uploads. A certificate password you save is passed on
  its command line, where other programs on your Mac could see it while TQSL runs. To offer
  your certificates' callsigns, ADIF Lint reads TQSL's certificate file (`certs/user`, public
  certificates only), never its private keys.
- **A DX cluster** is plain telnet, as DX clusters are: your callsign and everything the
  node sends travel unencrypted. ADIF Lint never logs in to one with a password, and closes
  the connection when the Map is closed or Show is unticked.
- **PSKReporter** asks the programs that query it for a contact email (its `appcontact`);
  ADIF Lint sends one only if you enter it in Settings → Spots.
- **Monitor** listens and never sends: on the UDP and TCP ports you tick, on `127.0.0.1`
  only unless you tick Accept from other computers. It writes only to the log you chose and
  to its queue file in the plugin config folder.
- **Settings** are kept in `ADIFLint.ini` in Nextpad++'s plugin config folder
  (`~/Library/Application Support/Nextpad++/plugins/Config/`).

See [SECURITY.md](SECURITY.md) to report a security problem.

## Command line

`build/adiflint` checks files from a terminal and prints `file:line:column: severity:
message`; the exit status is 1 when there are errors.

```bash
build/adiflint examples/try-me.adi
```

It can also fix lengths, repair every problem with a known repair (`--fix-all`), reformat, sort (by date and time or by any fields), put fields in
order, remove duplicates, convert to and from CSV, print the summary, and write Cabrillo or
activation files. `build/adiflint --help` lists the
options, and the [user guide](docs/USER_GUIDE.md#command-line) describes them.

## Building and testing

```bash
cd build && ctest --output-on-failure
```

The tests check every validation rule against the ADIF specification and the official
ADIF test file, fuzz the parsers, and drive the built plugin through every window against
a simulated Nextpad++, with saved sample replies in place of the online services.
[CONTRIBUTING.md](CONTRIBUTING.md) covers the build, the tests, the project layout
and the release steps.

## Limits

- Nextpad++ doesn't let plugins supply a lexer or write to the status bar, so colours are
  painted for the lines on screen, and summaries appear in a tip at the caret.
- Only the active document is checked.
- The online services were tested against saved sample replies, not the live services;
  the DX cluster against a stand-in node on the Mac, with spot lines in the format of
  DXSpider's source code, and once against a live DXSpider node (13 of 13 spots read,
  2026-10-19).
- A spot that doesn't say where the station is (Spothole's place, or a grid) is drawn at
  the country data's place for its call, often the middle of the country.
- No SOTA spots: the SOTA API's terms don't allow software written with AI tools without
  the SOTA team's approval. SOTA tracking and export work offline.
- Club Log, World Radio League, HRDLog.net and HamQTH offer no documented way to download
  QSOs or confirmations, so there is no Import from them. HAMLOG.online publishes no API for
  other programs, so ADIF Lint doesn't upload to it. eQSL documents only its InBox (the eQSLs others sent you), so Import
  from eQSL offers the QSOs your log lacks without ticking them: they are the other
  station's records.
- ADX (XML) files are not handled.
- The user guide, the ADIF specification's field descriptions and place names are in
  English in every language. Windows already open keep their language until Nextpad++
  restarts.

The [user guide](docs/USER_GUIDE.md#limits) lists the rest.

## Documentation

- [User guide](docs/USER_GUIDE.md): every window, option and rule.
- [Changelog](CHANGELOG.md): what changed in each version.
- [Contributing](CONTRIBUTING.md): building, testing and releasing.
- [Security](SECURITY.md): reporting a problem, and how your data is handled.

## Licence and credits

ADIF Lint is licensed under the [GNU General Public License v3](LICENSE), the licence of
Nextpad++ and its plugins.

- The validation tables and field descriptions are generated from the
  [ADIF 3.1.8 specification](https://www.adif.org/318/ADIF_318.htm) and its JSON export, and
  what each version from 3.0.2 on holds from those versions' specifications
  ([`spec/adif-history.md`](spec/adif-history.md)), published by the ADIF Development Group
  for developers.
- `data/cty.csv` is Jim Reisert AD1C's [Big CTY](https://www.country-files.com/) country
  file, under the MIT licence ([`data/cty-copyright.txt`](data/cty-copyright.txt)).
- The Map draws [Natural Earth](https://www.naturalearthdata.com)'s land, lakes, rivers,
  borders, countries, map subunits, US states and counties, urban areas, cities and shaded
  relief (public domain), and CQ and ITU zones from HB9HIL's
  [hamradio-zones-geojson](https://github.com/HB9HIL/hamradio-zones-geojson) under the MIT
  licence ([`data/zones-license.txt`](data/zones-license.txt)); see
  [`data/SOURCE.md`](data/SOURCE.md). Colour by band uses
  [PSKReporter](https://pskreporter.info)'s band colours.
- Space weather and the aurora forecast come from NOAA's Space Weather Prediction Center
  (public domain), only when you turn them on; the NCDXF beacon schedule is from
  [ncdxf.org](https://www.ncdxf.org/beacon/).
- POTA's park list is not included: Settings downloads it from [pota.app](https://pota.app)
  when you ask. ADIF Lint is not affiliated with Parks on the Air, a registered service mark.
- Park outlines are not included either: Settings downloads them when you ask, from
  OpenStreetMap through Overpass (© OpenStreetMap contributors, ODbL), pota-map.info (DK5UR's
  compilation of government park data) and USGS's PAD-US (public domain); the Map credits
  each. See [`data/SOURCE.md`](data/SOURCE.md).
- Map Detail is OpenStreetMap data, © OpenStreetMap contributors under the
  [ODbL](https://www.openstreetmap.org/copyright), from [Protomaps](https://protomaps.com)'
  daily builds; it is not included, and Settings downloads the regions you choose.
- IOTA's group list is © RSGB and IOTA Ltd and is not included: Settings downloads it from
  [iota-world.org](https://www.iota-world.org), when you ask, for your own use. IOTA is a
  registered trade mark of the RSGB.
- `third_party/` holds the Nextpad++ plugin header (GPL v3) and the Scintilla headers
  (Scintilla licence); see [`third_party/README.md`](third_party/README.md).
- HamQTH data is credited in the Enrich window, as HamQTH asks.

Nextpad++ and Notepad++ are the names of their respective projects. QRZ.com, LoTW, Club
Log, eQSL, POTA, WWFF and SOTA are the names of their services and programs; ADIF Lint is
not affiliated with any of them.
