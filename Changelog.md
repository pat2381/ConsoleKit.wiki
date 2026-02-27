# Changelog

Alle relevanten Änderungen werden hier dokumentiert. Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.0.0/), die Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/).

---

## [1.0.0] — 2025-XX-XX

Erste öffentliche Version.

### Hinzugefügt

- **`ConsoleTheme`** — Theme-System mit 16 Farbrollen und 3 eingebauten Themes (`Default`, `Retro`, `HighContrast`)
- **`ConsoleWriter`** — Thread-safe Basisklasse für alle Ausgaben (`WriteHeader`, `WriteSection`, `WriteSuccess`, `WriteError`, `WriteWarning`, `WriteInfo`, `WriteMuted`, `WriteHighlight`, `WriteKeyValue`, `WriteSeparator`)
- **`ProgressBar`** — Determinater Fortschrittsbalken mit ETA, Throughput, 4 eingebauten Stilen; implementiert `IProgress<int>` und `IDisposable`
- **`ProgressBarStyle`** — `record`-Typ mit `with`-Expression-Support
- **`Spinner`** — Indeterminater Spinner mit 8 eingebauten Animationsstilen; implementiert `IDisposable`
- **`StepTracker`** — Pipeline-Visualisierung mit 5 Status-Icons; implementiert `IDisposable`
- **`ConsoleTable`** — Fluent Table Builder mit Box-Drawing-Zeichen, `WithMaxColumnWidth`, `AddRows<T>` Generic-Überladung
- **`Prompt`** — `Ask`, `AskRequired`, `AskInt`, `AskDouble`, `AskPassword`, `Confirm`, `Select`, `MultiSelect`, `PressAnyKey`
- **`CK`** — Statische Facade-Klasse als zentraler Einstiegspunkt

---

## Versionsschema

ConsoleKit folgt [Semantic Versioning](https://semver.org/lang/de/):

- **MAJOR** (`2.0.0`) — Breaking Changes in der öffentlichen API
- **MINOR** (`1.1.0`) — Neue Features, rückwärtskompatibel
- **PATCH** (`1.0.1`) — Bugfixes, rückwärtskompatibel

Breaking Changes werden zusätzlich in den [Release Notes](https://github.com/yourname/ConsoleKit/releases) dokumentiert.
