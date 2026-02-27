# Thread-Safety

ConsoleKit ist von Grund auf für den Einsatz in multi-threaded Umgebungen ausgelegt. Diese Seite erklärt wie die Synchronisierung intern funktioniert.

---

## Überblick

| Klasse | Mechanismus |
|---|---|
| `ConsoleWriter` | `lock (_lock)` um alle Console-Aufrufe |
| `ProgressBar` | `lock (_lock)` + `volatile` flags + Timer-Stop in `Complete()` |
| `Spinner` | `lock (_lock)` + `volatile` flags + Timer-Stop in `Stop()` |
| `StepTracker` | `lock (_lock)` um Redraw |
| `ConsoleTable` | Kein Lock — `Write()` ist nicht für parallele Aufrufe gedacht |
| `Prompt` | Kein Lock — Nutzereingaben sind inherent sequenziell |

---

## `ConsoleWriter` — globaler Lock

Alle Ausgabemethoden teilen sich ein statisches Lock-Objekt:

```csharp
private static readonly object _lock = new();

public static void WriteSuccess(string message, string icon = "✓")
{
    lock (_lock)
    {
        Console.ForegroundColor = _theme.Success;
        Console.WriteLine($"  {icon}  {message}");
        Console.ResetColor();
    }
}
```

Das verhindert dass parallele Threads ihre Ausgaben vermischen. Allerdings: wer `Console.Write` direkt aufruft (ohne `ConsoleWriter`) umgeht diesen Lock.

> **Empfehlung:** Immer `ConsoleWriter` oder `CK` für Ausgaben verwenden, nie direkt `Console.Write` — besonders in multi-threaded Code.

---

## `ProgressBar` — drei Synchronisierungsebenen

```csharp
private readonly object _lock    = new();
private volatile bool   _disposed;
private volatile bool   _completed;
```

### Ebene 1: `volatile` für Flags

`_disposed` und `_completed` werden von mehreren Threads ohne Lock gelesen (schnelle Pfade). `volatile` stellt sicher dass Lese- und Schreiboperationen nicht vom Compiler oder der CPU umsortiert werden.

```csharp
// Timer-Callback (anderer Thread) — schneller Pfad ohne Lock
private void Render()
{
    if (_disposed) return;   // volatile read
    // ...
}
```

### Ebene 2: `lock` für Zustandsänderungen und Render

Der vollständige Render-Pfad und alle Zustandsänderungen laufen unter Lock:

```csharp
public void Report(int value)
{
    if (_completed) return;   // volatile read — kein Lock nötig
    lock (_lock)
        _current = Math.Clamp(value, 0, _total);
    Render();
}

private void Render()
{
    if (_disposed) return;
    lock (_lock)
    {
        // ... Console.SetCursorPosition, Console.Write, etc.
    }
}
```

### Ebene 3: Timer stoppen vor finalem Zustand

In `Complete()` wird der Timer **zuerst gestoppt** bevor der Endzustand gesetzt wird:

```csharp
public void Complete(string? message = null)
{
    // 1. Timer stoppen — ab jetzt keine Render()-Aufrufe mehr vom Timer
    _renderTimer.Change(Timeout.Infinite, Timeout.Infinite);

    // 2. Endzustand setzen (unter Lock)
    lock (_lock)
    {
        _current      = _total;
        _finalMessage = message ?? "";
        _completed    = true;
    }

    // 3. Letzter Render
    Render();
}
```

Ohne Schritt 1 würde der Timer-Thread alle 100ms den finalen `✓`-Status überschreiben.

---

## Cursor-Position — kritischer Abschnitt

Das Lesen und Setzen von `Console.CursorTop/CursorLeft` ist nicht atomar. Der Mustercode in allen Progress-Klassen:

```csharp
int savedTop  = Console.CursorTop;
int savedLeft = Console.CursorLeft;

try
{
    Console.SetCursorPosition(0, _cursorTop);   // zur reservierten Zeile
    // ... Ausgabe ...
}
catch { /* Terminal-Resize-Races ignorieren */ }
finally
{
    // Cursor IMMER wiederherstellen — auch bei Exception
    try { Console.SetCursorPosition(savedLeft, savedTop); }
    catch { /* ignore */ }
}
```

Der äußere `lock` stellt sicher dass kein anderer Thread dazwischenfunkt während Cursor-Position und Ausgabe zusammen eine atomare Operation bilden.

---

## Parallele ProgressBars

Mehrere `ProgressBar`-Instanzen können gleichzeitig laufen. Jede reserviert ihre eigene Zeile:

```csharp
// Jede Instanz speichert ihren _cursorTop beim Erstellen
var pb1 = new ProgressBar(100, "Download 1");   // Zeile 5
var pb2 = new ProgressBar(100, "Download 2");   // Zeile 6
var pb3 = new ProgressBar(100, "Download 3");   // Zeile 7
```

Da jede Instanz ihren eigenen Lock hat, können sie theoretisch gleichzeitig rendern. In der Praxis serialisiert der globale `ConsoleWriter`-Lock aber alle Console-Zugriffe — die Bars „warten" kurz aufeinander, was in der Praxis nicht wahrnehmbar ist.

---

## Was ConsoleKit nicht schützt

- **Direktes `Console.Write`** außerhalb von ConsoleKit — umgeht alle Locks
- **`CK.Theme`-Wechsel während aktiver ProgressBars/Spinners** — kann zu kurzzeitig falschen Farben führen
- **`ConsoleTable.Write()`** — ist nicht für parallele Aufrufe von mehreren Threads auf derselben Instanz gedacht

→ Weiter: [API-Referenz](API-Referenz)
