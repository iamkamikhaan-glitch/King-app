# Event Logger Pro

A generic, fully offline Android app for manually logging timestamped events during
any activity (sports, experiments, manufacturing/QA testing, lab observations,
game testing, etc.).

## Tech Stack
- Kotlin
- Jetpack Compose + Material 3
- Room Database
- MVVM architecture
- Zero external dependencies for export (hand-rolled CSV/XLSX/JSON writers)
- No internet permission, no ads, no login — fully offline

## How to open
1. Open Android Studio (Hedgehog / 2023.1.1 or newer recommended).
2. Choose "Open" and select the `EventLoggerPro` folder (the one containing
   `settings.gradle`).
3. Let Gradle sync (it will download the Compose BOM, Room, and Navigation
   dependencies — an internet connection is needed only for this one-time
   build-tooling download, not for the app itself at runtime).
4. Run on an emulator or device (minSdk 24 / Android 7.0+).

## Project layout
```
app/src/main/java/com/eventlogger/pro/
├── data/            Room entities + DAOs + AppDatabase
├── repository/      EventRepository (single source of truth)
├── viewmodel/       MainViewModel, HistoryViewModel, StatsViewModel
├── ui/
│   ├── screens/     MainScreen, HistoryScreen, StatsScreen
│   ├── components/  EventButtonGrid, TimelineChart
│   ├── navigation/  AppNavigation (bottom nav + NavHost)
│   └── theme/       Material 3 color/typography/theme
├── export/          CsvExporter, XlsxExporter, JsonExporter, ExportManager
└── util/            TimeUtils
```

## Feature notes

**Main Screen**
- Start / Pause / Resume / Stop / Reset controls, state-aware (only valid
  actions are shown/enabled at each stage).
- Live session timer (HH:MM:SS.mmm), current wall-clock time (updates every
  second), session date, and running total-event count.
- 8 event-logging buttons in a 2-column grid. Tap to log an event instantly;
  long-press any button to rename it (persisted in Room, so custom labels
  survive app restarts).
- After each tap, a lightweight dialog lets you attach an optional note
  without delaying the recorded timestamp — the timestamp/round/elapsed time
  are captured at the moment of the tap, before the dialog even appears.

**Each logged event stores:**
- Round number (sequential within the session)
- Button name (as configured at time of press)
- Timestamp with millisecond precision
- Elapsed session time (accounts for paused duration)
- Optional note

**History Screen**
- Search by button name or note text.
- Edit button name / note inline.
- Delete with a Snackbar "Undo" action.
- Export menu (top-right icon): CSV, Excel (.xlsx), or JSON, which writes
  the file to app cache and opens the Android share sheet.

**Statistics Screen**
- Total events.
- Count per button.
- Average / maximum / minimum interval between events — selectable for a
  specific button or across all buttons.
- Canvas-based timeline chart plotting every event along a time axis,
  color-coded by button.

## Design decisions worth knowing
- **XLSX export is hand-rolled** (raw OOXML written directly via
  `java.util.zip`) instead of using Apache POI, since POI's `poi-ooxml`
  artifact has known Android runtime incompatibilities (relies on classes
  not present in the Android runtime). This keeps the app dependency-light
  and fully offline-safe.
- **No `INTERNET` permission is declared anywhere** in the manifest — Gradle
  needs network access only at build time to fetch libraries, not at runtime.
- Session/elapsed time correctly subtracts paused duration, so the timer
  reflects "active" time, not wall-clock time, when you pause and resume.
