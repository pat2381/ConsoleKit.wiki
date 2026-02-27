# StepTracker

Der `StepTracker` visualisiert mehrstufige Prozesse — Deployments, Build-Pipelines, Installationsschritte — als eine feste Liste im Terminal. Jede Zeile wird direkt **überschrieben** wenn sich der Status ändert: keine endlose Ausgabe, nur ein sauberer, kompakter Block.

---

## Grundlegende Verwendung

```csharp
using ConsoleKit.Progress;

using var steps = new StepTracker("Deployment Pipeline",
    "Packages wiederherstellen",
    "Quellcode kompilieren",
    "Unit Tests ausführen",
    "Docker-Image bauen",
    "Kubernetes aktualisieren");

steps.Start(0);
await RestorePackagesAsync();
steps.Complete(0, "312 Pakete");

steps.Start(1);
await BuildAsync();
steps.Complete(1);

// ...
```

```
  ──────────────────────────────────────────────────
  Deployment Pipeline
  ──────────────────────────────────────────────────
   1. ✓  Packages wiederherstellen  ← 312 Pakete
   2. ✓  Quellcode kompilieren
   3. ►  Unit Tests ausführen  ← in progress…
   4. ○  Docker-Image bauen
   5. ○  Kubernetes aktualisieren
```

---

## Methoden

Alle Methoden akzeptieren den **0-basierten Index** des Schritts und einen optionalen Hinweistext.

### `Start(int index, string? note = null)`

Markiert einen Schritt als **laufend** (`►` cyan).

```csharp
steps.Start(2);
steps.Start(2, "in progress…");
```

### `Complete(int index, string? note = null)`

Markiert einen Schritt als **erfolgreich abgeschlossen** (`✓` grün).

```csharp
steps.Complete(2);
steps.Complete(2, "142 Tests bestanden");
steps.Complete(3, "sha256:a1b2c3d4");
```

### `Fail(int index, string? note = null)`

Markiert einen Schritt als **fehlgeschlagen** (`✗` rot).

```csharp
steps.Fail(2, "3 Tests fehlgeschlagen");
steps.Fail(2);
```

### `Skip(int index, string? note = null)`

Markiert einen Schritt als **übersprungen** (`–` grau). Typisch wenn vorherige Schritte fehlgeschlagen sind.

```csharp
steps.Skip(3, "übersprungen wegen Fehler in Schritt 3");
steps.Skip(4);
```

---

## Status-Icons

| Status | Symbol | Farbe | Wann verwenden |
|---|---|---|---|
| `Pending` (Initial) | `○` | Grau | Schritt noch nicht gestartet |
| `Running` | `►` | Cyan | Schritt läuft gerade |
| `Done` | `✓` | Grün | Erfolgreich abgeschlossen |
| `Failed` | `✗` | Rot | Fehlgeschlagen |
| `Skipped` | `–` | Grau | Übersprungen |

---

## Typisches Fehler-Handling-Muster

```csharp
using var steps = new StepTracker("CI/CD Pipeline",
    "Lint & Format",
    "Unit Tests",
    "Integration Tests",
    "Build & Package",
    "Deploy to Staging");

for (int i = 0; i < 5; i++)
{
    steps.Start(i);
    try
    {
        await RunStepAsync(i);
        steps.Complete(i);
    }
    catch (Exception ex)
    {
        steps.Fail(i, ex.Message);

        // Alle verbleibenden Schritte überspringen
        for (int j = i + 1; j < 5; j++)
            steps.Skip(j, "übersprungen wegen Fehler");

        CK.Error($"Pipeline abgebrochen in Schritt {i + 1}.");
        return;
    }
}

CK.Ok("Pipeline erfolgreich abgeschlossen!");
```

---

## `IsFinished`-Eigenschaft

Gibt `true` zurück wenn alle Schritte einen Terminalstatus haben (`Done`, `Failed` oder `Skipped`):

```csharp
using var steps = new StepTracker("Installation", "Schritt 1", "Schritt 2");

// ... Schritte ausführen ...

if (steps.IsFinished)
    CK.Ok("Alle Schritte abgeschlossen.");
```

---

## Hinweise

- **Schritte werden 0-basiert indiziert** — `steps.Complete(0)` ist der erste Schritt
- **Reihenfolge ist nicht erzwungen** — `Complete(3)` kann vor `Complete(1)` aufgerufen werden
- **`IDisposable`** — immer in einem `using`-Block verwenden, damit der Cursor nach dem letzten Schritt korrekt positioniert wird
- **Terminal-Resize** — bei drastischer Größenänderung während der Laufzeit kann die Darstellung kurz flackern; dies wird beim nächsten Update korrigiert

→ Weiter: [Tabellen](Tabellen)
