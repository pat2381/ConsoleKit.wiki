# Architektur & Konzepte

## Das zentrale Designprinzip

ConsoleKit ist um zwei Ideen herum gebaut:

1. **Theme-first** — kein einziger hardcodierter `ConsoleColor`-Wert im Code. Alle Farben kommen aus `ConsoleWriter.Theme`. Das ermöglicht Themes die zur Laufzeit gewechselt werden können.

2. **Facade + Fachklassen** — die `CK`-Klasse ist ein reiner Delegator ohne eigene Logik. Jede Fachklasse (`ProgressBar`, `ConsoleTable`, `Prompt`, …) ist für genau einen Verantwortungsbereich zuständig und kann unabhängig genutzt werden.

---

## Schichtenmodell

```
┌─────────────────────────────────────────────┐
│                  CK (Facade)                │  ← Einstiegspunkt für Nutzer
│  CK.Ok() → ConsoleWriter.WriteSuccess()     │
│  CK.Progress() → new ProgressBar(...)       │
└────────────────────┬────────────────────────┘
                     │
     ┌───────────────┼──────────────────┐
     ▼               ▼                  ▼
┌─────────┐   ┌──────────────┐   ┌──────────┐
│ Progress │   │    Tables    │   │  Prompts │
│  Bar     │   │ ConsoleTable │   │  Prompt  │
│  Spinner │   └──────┬───────┘   └────┬─────┘
│  Steps   │          │                │
└────┬─────┘          │                │
     │                ▼                ▼
     └──────► ConsoleWriter (Core) ◄───┘
                      │
                      ▼
             ConsoleTheme (Themes)
```

`ConsoleWriter` ist der einzige Ort der direkt `Console.Write`, `Console.ForegroundColor` etc. aufruft (außer innerhalb der Progress-Klassen, die ihren eigenen Render-Pfad benötigen, aber ebenfalls `ConsoleWriter.Theme` konsultieren).

---

## Lebenszyklus von ProgressBar und Spinner

Beide Klassen starten beim Erzeugen sofort einen `System.Threading.Timer`:

```
new ProgressBar(...)
    │
    ├── Console.CursorTop merken  (Zeile reservieren)
    ├── Console.WriteLine()       (eine Zeile vorschreiben)
    └── Timer starten             (alle 100ms → Render())

pb.Report(50)
    │
    ├── _current = 50  (unter lock)
    └── Render()       (sofort neu zeichnen)

pb.Complete("Fertig!")
    │
    ├── Timer stoppen              (Change(Infinite, Infinite))
    ├── _current = _total          (unter lock)
    ├── _finalMessage setzen
    └── Render()                   (letzter Render mit ✓-Nachricht)

pb.Dispose()
    │
    ├── _disposed = true
    ├── Timer freigeben
    └── Cursor hinter die Bar-Zeile setzen
```

Der Timer wird in `Complete()` **sofort gestoppt** bevor der Endzustand gerendert wird — sonst würde der Hintergrundtimer den finalen `✓`-Status jede 100ms überschreiben.

---

## Thread-Safety-Modell

Drei Mechanismen arbeiten zusammen:

| Mechanismus | Verwendung |
|---|---|
| `lock (_lock)` | Schützt alle Render-Operationen und Zustandsänderungen |
| `volatile bool` | `_disposed`, `_completed`, `_stopped` — atomare Flags die über Thread-Grenzen lesbar sind ohne Lock |
| `Timer.Change(Infinite, Infinite)` | Stoppt den Timer-Callback bevor der finale Zustand gesetzt wird |

Mehr Details: → [Thread-Safety](Thread-Safety)

---

## `IDisposable`-Kontrakt

Alle animierten Klassen implementieren `IDisposable`. Der `using`-Block ist die empfohlene Nutzungsform:

```csharp
// ✓ Empfohlen — Cursor wird immer korrekt gesetzt, auch bei Exceptions
using var pb = new ProgressBar(100, "Laden");
await DoWorkAsync();
pb.Complete("Fertig");

// Wenn kein using verwendet wird, muss Dispose() explizit aufgerufen werden
var pb = new ProgressBar(100, "Laden");
try { ... }
finally { pb.Dispose(); }
```

**Verhalten bei Dispose ohne explizites Complete/Fail:**

| Klasse | Verhalten |
|---|---|
| `ProgressBar` | Führt einen letzten Render mit dem aktuellen Stand aus |
| `Spinner` | Zeigt ein neutrales `–`-Symbol (kein `✗`) |
| `StepTracker` | Setzt den Cursor hinter die letzte Step-Zeile |

---

## Warum kein Interface für `CK`?

`CK` ist bewusst als statische Klasse statt als Interface gestaltet. Konsolenausgabe ist inherent global — es gibt genau eine `stdout`, ein `Console.CursorTop` und ein aktives Theme. Ein Interface würde Testbarkeit suggerieren die in der Praxis kaum möglich ist (da `Console` selbst statisch ist).

Für Tests empfehlen wir `Console.SetOut(new StringWriter())` zu verwenden um die Ausgabe umzuleiten.
