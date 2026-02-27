# Spinner

Der `Spinner` zeigt eine animierte Zeile für Operationen mit **unbekannter Dauer** — also immer dann wenn kein Prozentwert verfügbar ist. Er animiert sich selbst über einen Hintergrundtimer und unterstützt das Aktualisieren der Beschriftung während der Laufzeit.

---

## Grundlegende Verwendung

```csharp
using ConsoleKit.Progress;

using var spin = new Spinner("Verbinde mit Datenbank…");
var connection = await ConnectAsync();
spin.Complete($"Verbunden! ({connection.ServerVersion})");
```

```
  ⠹  Verbinde mit Datenbank…          ← animiert während der Laufzeit
  ✓  Verbunden! (PostgreSQL 16.2)     ← nach Complete()
```

---

## Methoden

### `Complete(string? message = null)`

Stoppt die Animation und zeigt ein **grünes `✓`** mit optionaler Nachricht.

```csharp
spin.Complete();                           // Zeigt den ursprünglichen Label-Text
spin.Complete("Fertig in 2,3s");          // Eigene Nachricht
```

### `Fail(string? message = null)`

Stoppt die Animation und zeigt ein **rotes `✗`**.

```csharp
spin.Fail();
spin.Fail("Verbindung abgelehnt: Port 5432 nicht erreichbar");
```

### `Warn(string? message = null)`

Stoppt die Animation und zeigt ein **gelbes `⚠`**.

```csharp
spin.Warn("Timeout — Retry in 5 Sekunden");
```

### `UpdateLabel(string label)`

Aktualisiert den angezeigten Text **während** der Spinner noch läuft. Nützlich für mehrstufige Operationen die einen einzigen Spinner verwenden:

```csharp
using var spin = new Spinner("Initialisierung…");

spin.UpdateLabel("Lade Konfiguration…");
await LoadConfigAsync();

spin.UpdateLabel("Verbinde mit Services…");
await ConnectServicesAsync();

spin.UpdateLabel("Starte Anwendung…");
await StartAsync();

spin.Complete("Anwendung gestartet");
```

---

## Animations-Stile

`SpinnerStyle` bietet 8 eingebaute Sequenzen als `string[]`:

| Konstante | Frames | Beschreibung |
|---|---|---|
| `SpinnerStyle.Dots` | `⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏` | Braille-Punkte — Standard |
| `SpinnerStyle.Line` | `- \ \| /` | Klassischer ASCII |
| `SpinnerStyle.Circle` | `◐◓◑◒` | Rotierende Halbkreise |
| `SpinnerStyle.Arrows` | `←↖↑↗→↘↓↙` | Richtungspfeile |
| `SpinnerStyle.Triangle` | `◢◣◤◥` | Rotierende Dreiecke |
| `SpinnerStyle.Pulse` | `█▓▒░▒▓` | Pulsierendes Füllzeichen |
| `SpinnerStyle.Bounce` | `⠁⠂⠄⠂` | Springender Punkt |
| `SpinnerStyle.Clock` | `🕐🕑🕒…🕛` | Uhr-Emoji (Unicode) |

```csharp
var spin = new Spinner("Arbeite…", SpinnerStyle.Circle);
var spin = new Spinner("Arbeite…", SpinnerStyle.Pulse);
```

### Eigene Frames

Jedes `string[]`-Array kann als Frame-Sequenz verwendet werden:

```csharp
// Eigene Animation
var spin = new Spinner("Arbeite…",
    frames: ["◜","◠","◝","◞","◡","◟"],
    intervalMs: 120);

// Sehr schnell
var spin = new Spinner("Flash…",
    frames: SpinnerStyle.Line,
    intervalMs: 40);

// Langsam
var spin = new Spinner("Lade…",
    frames: SpinnerStyle.Pulse,
    intervalMs: 200);
```

---

## Verhalten bei `Dispose()`

Wenn ein `Spinner` disposed wird ohne dass `Complete()`, `Fail()` oder `Warn()` aufgerufen wurde, zeigt er ein **neutrales `–`** in der Theme-Farbe `Muted` — kein Fehler-Icon.

```csharp
// ✓ Kein falsches Fehler-Symbol bei Exception
using var spin = new Spinner("Verarbeite…");
await RiskyOperationAsync();  // wirft Exception
// Dispose zeigt: –  Verarbeite…

// ✓ Explizit bei Fehler
using var spin = new Spinner("Verarbeite…");
try
{
    await RiskyOperationAsync();
    spin.Complete("Erfolgreich");
}
catch (Exception ex)
{
    spin.Fail($"Fehler: {ex.Message}");
}
```

---

## Kombination mit StepTracker

Spinner und StepTracker können kombiniert werden — der Spinner läuft innerhalb eines Schritts:

```csharp
using var steps = CK.Steps("Pipeline", "Build", "Test", "Deploy");

steps.Start(0);
using (var spin = new Spinner("Kompiliere Quellcode…"))
{
    await BuildAsync();
    spin.Complete();
}
steps.Complete(0, "bin/Release");

steps.Start(1);
using (var spin = new Spinner("Führe Tests aus…", SpinnerStyle.Dots))
{
    var result = await TestAsync();
    if (result.Failed > 0)
        spin.Fail($"{result.Failed} Tests fehlgeschlagen");
    else
        spin.Complete($"{result.Passed} Tests bestanden");
}
```

→ Weiter: [StepTracker](StepTracker)
