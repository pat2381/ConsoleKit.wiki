# API-Referenz

Vollständige Übersicht aller öffentlichen Typen, Eigenschaften und Methoden.

---

## `CK` — Facade

Namespace: `ConsoleKit`

### Eigenschaften

| Eigenschaft | Typ | Beschreibung |
|---|---|---|
| `CK.Theme` | `ConsoleTheme` | Aktives Theme (get/set) |

### Ausgabe

| Methode | Beschreibung |
|---|---|
| `CK.Header(title, subtitle?)` | Bildschirm löschen + zentrierte Titelbox |
| `CK.Section(title)` | Abschnittstitel mit Trennlinien |
| `CK.Ok(message)` | ✓ Grüne Erfolgsmeldung |
| `CK.Error(message)` | ✗ Rote Fehlermeldung |
| `CK.Warn(message)` | ⚠ Gelbe Warnung |
| `CK.Info(message)` | ℹ Cyan Info |
| `CK.Muted(message)` | → Gedämpfte Nachricht |
| `CK.Highlight(message)` | ★ Hervorgehobene Nachricht |
| `CK.KeyValue(key, value)` | Schlüssel: Wert Ausgabe |
| `CK.Separator(ch = '─')` | Horizontale Trennlinie |
| `CK.Blank()` | Leerzeile |

### Progress

| Methode | Rückgabe | Beschreibung |
|---|---|---|
| `CK.Progress(total, label, style?)` | `ProgressBar` | Fortschrittsbalken erstellen |
| `CK.Spin(label, frames?)` | `Spinner` | Animierten Spinner erstellen |
| `CK.Steps(title, params steps)` | `StepTracker` | Pipeline-Tracker erstellen |

### Tabellen

| Methode | Rückgabe | Beschreibung |
|---|---|---|
| `CK.Table(params headers)` | `ConsoleTable` | Tabellen-Builder erstellen |

### Prompts

| Methode | Rückgabe | Beschreibung |
|---|---|---|
| `CK.Ask(question, default?)` | `string?` | Texteingabe, optional |
| `CK.AskRequired(question)` | `string` | Texteingabe, Pflichtfeld |
| `CK.AskInt(question, min?, max?, def?)` | `int` | Integer mit Validierung |
| `CK.AskDouble(question, min?, max?, def?)` | `double` | Double mit Validierung |
| `CK.AskPassword(question?)` | `string` | Maskierte Passworteingabe |
| `CK.Confirm(question, defaultYes?)` | `bool` | Ja/Nein-Frage |
| `CK.Select(title, params options)` | `int` | Einfachauswahl (0-basiert) |
| `CK.MultiSelect(title, params options)` | `int[]` | Mehrfachauswahl (0-basiert) |
| `CK.PressAnyKey(message?)` | `void` | Warten auf Tastendruck |

---

## `ConsoleTheme`

Namespace: `ConsoleKit.Themes`

```csharp
public sealed class ConsoleTheme
```

### Statische Felder

| Feld | Beschreibung |
|---|---|
| `ConsoleTheme.Default` | Cyan/Blau-Theme (Standard) |
| `ConsoleTheme.Retro` | Grün-Terminal-Theme |
| `ConsoleTheme.HighContrast` | Weiß/Grau-Theme |

### `init`-Eigenschaften

`Header`, `Separator`, `SectionTitle`, `Success`, `Error`, `Warning`, `Info`, `Progress`, `ProgressFill`, `Prompt`, `MenuOption`, `TableHeader`, `TableRow`, `TableAlt`, `Muted`, `Highlight`

Alle vom Typ `ConsoleColor`.

---

## `ConsoleWriter`

Namespace: `ConsoleKit.Core`

### Eigenschaften

| Eigenschaft | Typ | Standard | Beschreibung |
|---|---|---|---|
| `ConsoleWriter.Theme` | `ConsoleTheme` | `Default` | Aktives Theme (null → Default) |
| `ConsoleWriter.MaxWidth` | `int` | `80` | Max. Breite für Trennlinien |

### Methoden

| Methode | Beschreibung |
|---|---|
| `WriteHeader(title, subtitle?)` | Bildschirm löschen + Header |
| `WriteSection(title)` | Section mit Trennlinien |
| `WriteSuccess(message, icon?)` | Status-Ausgabe grün |
| `WriteError(message, icon?)` | Status-Ausgabe rot |
| `WriteWarning(message, icon?)` | Status-Ausgabe gelb |
| `WriteInfo(message, icon?)` | Status-Ausgabe cyan |
| `WriteMuted(message, icon?)` | Status-Ausgabe grau |
| `WriteHighlight(message, icon?)` | Status-Ausgabe magenta |
| `WriteKeyValue(key, value, keyColor?, valueColor?)` | Schlüssel-Wert-Paar |
| `Write(text, color)` | Farbiger Text ohne Newline |
| `WriteLine(text, color)` | Farbiger Text mit Newline |
| `WriteLine()` | Leerzeile |
| `WriteSeparator(ch?)` | Trennlinie |

---

## `ProgressBar`

Namespace: `ConsoleKit.Progress` — implementiert `IProgress<int>`, `IDisposable`

### Konstruktor

```csharp
ProgressBar(int total = 100, string label = "Progress", ProgressBarStyle? style = null)
```

### Methoden

| Methode | Beschreibung |
|---|---|
| `Report(int value)` | Absoluten Wert setzen (0…total) |
| `Increment(int step = 1)` | Relativer Fortschritt |
| `Complete(string? message = null)` | Timer stoppen + Abschlussmeldung |
| `Dispose()` | Ressourcen freigeben, Cursor positionieren |

---

## `ProgressBarStyle`

Namespace: `ConsoleKit.Progress` — `sealed record`

### Statische Felder

`Default`, `Slim`, `Block`, `Smooth`

### `init`-Eigenschaften

| Eigenschaft | Typ | Standard |
|---|---|---|
| `Fill` | `char` | `█` |
| `Empty` | `char` | `░` |
| `Left` | `char` | `[` |
| `Right` | `char` | `]` |
| `Width` | `int` | `40` |
| `ShowPercent` | `bool` | `true` |
| `ShowEta` | `bool` | `true` |
| `ShowThroughput` | `bool` | `false` |

---

## `Spinner`

Namespace: `ConsoleKit.Progress` — implementiert `IDisposable`

### Konstruktor

```csharp
Spinner(string label = "Working…", string[]? frames = null, int intervalMs = 80)
```

### Methoden

| Methode | Beschreibung |
|---|---|
| `UpdateLabel(string label)` | Label während Laufzeit ändern |
| `Complete(string? message = null)` | ✓ Grün stoppen |
| `Fail(string? message = null)` | ✗ Rot stoppen |
| `Warn(string? message = null)` | ⚠ Gelb stoppen |
| `Dispose()` | Neutral `–` stoppen wenn kein explizites Stop |

---

## `SpinnerStyle`

Namespace: `ConsoleKit.Progress` — statische Klasse

Felder: `Dots`, `Line`, `Arrows`, `Bounce`, `Circle`, `Triangle`, `Clock`, `Pulse` — alle `string[]`.

---

## `StepTracker`

Namespace: `ConsoleKit.Progress` — implementiert `IDisposable`

### Konstruktor

```csharp
StepTracker(string title, params string[] steps)
```

### Eigenschaften

| Eigenschaft | Typ | Beschreibung |
|---|---|---|
| `IsFinished` | `bool` | True wenn alle Schritte Done/Failed/Skipped |

### Methoden

| Methode | Beschreibung |
|---|---|
| `Start(int index, string? note = null)` | ► Laufend |
| `Complete(int index, string? note = null)` | ✓ Abgeschlossen |
| `Fail(int index, string? note = null)` | ✗ Fehlgeschlagen |
| `Skip(int index, string? note = null)` | – Übersprungen |
| `Dispose()` | Cursor hinter letzten Schritt setzen |

---

## `ConsoleTable`

Namespace: `ConsoleKit.Tables`

### Factory

```csharp
ConsoleTable ConsoleTable.Create(params string[] headers)
```

### Fluent-Methoden

| Methode | Rückgabe | Beschreibung |
|---|---|---|
| `WithTitle(string title)` | `ConsoleTable` | Überschrift setzen |
| `WithAlternateRows(bool alt = true)` | `ConsoleTable` | Alternating Rows |
| `WithRowNumbers(bool show = true)` | `ConsoleTable` | `#`-Spalte |
| `WithMaxColumnWidth(int max)` | `ConsoleTable` | Spaltenbreite begrenzen |
| `AddRow(params string[] cells)` | `ConsoleTable` | Zeile hinzufügen |
| `AddRows(IEnumerable<string[]>)` | `ConsoleTable` | Mehrere Zeilen |
| `AddRows<T>(IEnumerable<T>, params Func<T,string>[])` | `ConsoleTable` | Typsichere Zeilen |
| `Write()` | `void` | Tabelle in Konsole ausgeben |

---

## `Prompt`

Namespace: `ConsoleKit.Prompts` — statische Klasse

| Methode | Rückgabe | Beschreibung |
|---|---|---|
| `Ask(question, default?)` | `string?` | Texteingabe optional |
| `AskRequired(question)` | `string` | Texteingabe Pflicht |
| `AskInt(question, min?, max?, default?)` | `int` | Integer mit Validierung |
| `AskDouble(question, min?, max?, default?)` | `double` | Double mit Validierung |
| `AskPassword(question?)` | `string` | Maskierte Eingabe |
| `Confirm(question, defaultYes?)` | `bool` | Ja/Nein |
| `Select(title, params options)` | `int` | Einfachauswahl (0-basiert) |
| `MultiSelect(title, params options)` | `int[]` | Mehrfachauswahl (0-basiert) |
| `PressAnyKey(message?)` | `void` | Tastendruck abwarten |

---

## `StepStatus`

Namespace: `ConsoleKit.Progress` — `enum`

```csharp
public enum StepStatus { Pending, Running, Done, Failed, Skipped }
```
