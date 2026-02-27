# Ausgabe & Formatierung

`ConsoleWriter` (bzw. die `CK`-Shortcuts) bieten alle Methoden für formatierte, theme-bewusste Ausgabe.

---

## Header

`CK.Header()` löscht den Bildschirm und rendert eine zentrierte Titelbox mit doppelter Trennlinie.

```csharp
CK.Header("Mein Tool");
CK.Header("Mein Tool", "Deployment v2.0 — Production");
```

```
══════════════════════════════════════════════════════════════════════
                         Mein Tool
                Deployment v2.0 — Production
══════════════════════════════════════════════════════════════════════
```

> Die Breite der Trennlinie richtet sich nach `ConsoleWriter.MaxWidth` (Standard: 80) bzw. der Terminalbreite, je nachdem was kleiner ist.

---

## Section

`CK.Section()` erstellt einen beschrifteten Abschnitt mit einfachen Trennlinien. Ideal um längere Ausgaben in thematische Blöcke zu gliedern.

```csharp
CK.Section("Datenbankverbindung");
CK.Section("Ergebnisse");
```

```
──────────────────────────────────────────────────────────────────────
  Datenbankverbindung
──────────────────────────────────────────────────────────────────────
```

---

## Statusmeldungen

Sechs Typen von Statusmeldungen, je mit passendem Icon und Theme-Farbe:

```csharp
CK.Ok("Backup erfolgreich abgeschlossen");
CK.Error("Verbindung abgebrochen: Connection refused");
CK.Warn("Speicherplatz niedrig: noch 500 MB frei");
CK.Info("Neue Version verfügbar: v1.2.0");
CK.Muted("DEBUG: Konfiguration geladen aus /etc/app.conf");
CK.Highlight("★ Pro-Feature aktiviert: erweiterte Logs");
```

```
  ✓  Backup erfolgreich abgeschlossen         ← Grün
  ✗  Verbindung abgebrochen: Connection refused ← Rot
  ⚠  Speicherplatz niedrig: noch 500 MB frei  ← Gelb
  ℹ  Neue Version verfügbar: v1.2.0           ← Cyan
  →  DEBUG: Konfiguration geladen ...         ← Dunkelgrau
  ★  Pro-Feature aktiviert: erweiterte Logs   ← Magenta
```

### Eigene Icons

Über `ConsoleWriter` direkt können auch eigene Icons übergeben werden:

```csharp
using ConsoleKit.Core;

ConsoleWriter.WriteSuccess("Deploy abgeschlossen", icon: "🚀");
ConsoleWriter.WriteError("Kritischer Fehler",      icon: "💥");
ConsoleWriter.WriteInfo("Checkpoint erreicht",     icon: "📍");
```

---

## Key-Value-Paare

Ideal für die Ausgabe von Konfigurationen, Systeminfos oder Zusammenfassungen:

```csharp
CK.KeyValue("Umgebung",  "Production");
CK.KeyValue("Host",      "prod-01.example.com");
CK.KeyValue("Port",      "5432");
CK.KeyValue("Verbunden", "ja");
```

```
  Umgebung: Production
  Host:     prod-01.example.com
  Port:     5432
  Verbunden: ja
```

Optionale Farbparameter für Key und Value:

```csharp
using ConsoleKit.Core;

ConsoleWriter.WriteKeyValue("Status", "ONLINE",
    keyColor:   ConsoleColor.Gray,
    valueColor: ConsoleColor.Green);
```

---

## Separator

Einfache Trennlinie, wahlweise mit beliebigem Füllzeichen:

```csharp
CK.Separator();       // ────────────────────  (─)
CK.Separator('═');    // ════════════════════  (═)
CK.Separator('·');    // ····················  (·)
```

---

## Leerzeile

```csharp
CK.Blank();
// entspricht Console.WriteLine()
```

---

## Direkte Farbausgabe

Für Sonderfälle bietet `ConsoleWriter` Methoden für direkte farbige Ausgabe:

```csharp
using ConsoleKit.Core;

// Mit Zeilenumbruch
ConsoleWriter.WriteLine("Beliebiger Text", ConsoleColor.Cyan);

// Ohne Zeilenumbruch (für inline-Ausgaben)
ConsoleWriter.Write("Status: ", ConsoleColor.Gray);
ConsoleWriter.Write("ONLINE",   ConsoleColor.Green);
ConsoleWriter.WriteLine();
```

---

## MaxWidth konfigurieren

Die maximale Breite von Trennlinien und Header lässt sich anpassen:

```csharp
using ConsoleKit.Core;

ConsoleWriter.MaxWidth = 120;  // Standard: 80
```

Die tatsächliche Breite ist immer `Math.Min(MaxWidth, Console.WindowWidth - 1)` — die Terminalbreite wird nie überschritten.

---

## Übersicht: `CK` vs. `ConsoleWriter`

| `CK`-Shortcut | `ConsoleWriter`-Methode |
|---|---|
| `CK.Header(title, subtitle?)` | `ConsoleWriter.WriteHeader(title, subtitle?)` |
| `CK.Section(title)` | `ConsoleWriter.WriteSection(title)` |
| `CK.Ok(msg)` | `ConsoleWriter.WriteSuccess(msg)` |
| `CK.Error(msg)` | `ConsoleWriter.WriteError(msg)` |
| `CK.Warn(msg)` | `ConsoleWriter.WriteWarning(msg)` |
| `CK.Info(msg)` | `ConsoleWriter.WriteInfo(msg)` |
| `CK.Muted(msg)` | `ConsoleWriter.WriteMuted(msg)` |
| `CK.Highlight(msg)` | `ConsoleWriter.WriteHighlight(msg)` |
| `CK.KeyValue(key, value)` | `ConsoleWriter.WriteKeyValue(key, value)` |
| `CK.Separator(ch?)` | `ConsoleWriter.WriteSeparator(ch?)` |
| `CK.Blank()` | `Console.WriteLine()` |

→ Weiter: [ProgressBar](ProgressBar)
