# ProgressBar

Die `ProgressBar`-Klasse zeigt einen animierten Fortschrittsbalken auf einer reservierten Terminal-Zeile. Sie aktualisiert sich automatisch alle 100ms über einen Hintergrundtimer und implementiert `IProgress<int>` sowie `IDisposable`.

---

## Grundlegende Verwendung

```csharp
using ConsoleKit.Progress;

using var pb = new ProgressBar(total: 100, label: "Downloading");

for (int i = 0; i <= 100; i++)
{
    pb.Report(i);          // absoluten Wert setzen
    await DownloadAsync();
}

pb.Complete("Download abgeschlossen");
```

```
  Downloading           [████████████████░░░░░░░░░░░░░░░░░░░░░░░░]  40%  40/100  ETA 0m36s
  ✓  Download abgeschlossen
```

> **Wichtig:** `Complete()` immer vor `Dispose()` aufrufen (oder vor dem Ende des `using`-Blocks), wenn eine Abschlussmeldung angezeigt werden soll. Ein `using`-Block ohne `Complete()` rendert den letzten bekannten Stand.

---

## Methoden

### `Report(int value)`

Setzt den Fortschritt auf einen **absoluten Wert** (0 bis `total`). Löst einen sofortigen Render aus.

```csharp
pb.Report(0);    // Anfang
pb.Report(50);   // Mitte
pb.Report(100);  // Ende (entspricht Complete() ohne Nachricht)
```

### `Increment(int step = 1)`

Erhöht den Fortschritt **relativ** um `step`. Nützlich wenn kein absoluter Zähler vorhanden ist.

```csharp
foreach (var datei in dateien)
{
    await VerarbeiteDatei(datei);
    pb.Increment();       // +1
}

// Oder größere Schritte
pb.Increment(10);         // +10
```

### `Complete(string? message = null)`

Stoppt den Timer, setzt den Fortschritt auf 100% und zeigt optional eine Abschlussmeldung mit `✓`-Icon.

```csharp
pb.Complete();                          // Kein Text, nur 100%
pb.Complete("1.234 Dateien kopiert");  // Mit Nachricht
```

### `IProgress<int>.Report(int value)`

`ProgressBar` implementiert `IProgress<int>` — sie kann direkt an APIs übergeben werden die dieses Interface erwarten:

```csharp
using var pb = new ProgressBar(100, "Konvertierung");
IProgress<int> progress = pb;

// Viele .NET-APIs akzeptieren IProgress<int>
await converter.ConvertAsync(inputPath, outputPath, progress: pb);
pb.Complete();
```

---

## Visuell-Stile (`ProgressBarStyle`)

`ProgressBarStyle` ist ein `record` — Stile können mit `with { }` nicht-destruktiv angepasst werden.

### Eingebaute Stile

```
Default:  [████████████████░░░░░░░░░░░░░░░░░░░░░░░░]
Slim:     |▬▬▬▬▬▬▬▬▬▬─────────────────────────────|
Block:    ▐■■■■■■■■■■□□□□□□□□□□□□□□□□□□□□□□□□□□□□▌
Smooth:   ╠━━━━━━━━━━╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╣
```

```csharp
using var pb = new ProgressBar(100, "Label", ProgressBarStyle.Default);
using var pb = new ProgressBar(100, "Label", ProgressBarStyle.Slim);
using var pb = new ProgressBar(100, "Label", ProgressBarStyle.Block);
using var pb = new ProgressBar(100, "Label", ProgressBarStyle.Smooth);
```

### Stile anpassen mit `with`

```csharp
// Breiter Balken mit Throughput
var myStyle = ProgressBarStyle.Default with
{
    Width          = 50,
    ShowPercent    = true,
    ShowEta        = true,
    ShowThroughput = true,
};

// Kompakter Stil ohne ETA
var kompakt = ProgressBarStyle.Slim with
{
    ShowEta     = false,
    ShowPercent = false,
};
```

### Komplett eigener Stil

```csharp
var custom = new ProgressBarStyle
{
    Fill           = '▓',
    Empty          = '░',
    Left           = '|',
    Right          = '|',
    Width          = 60,
    ShowPercent    = true,
    ShowEta        = true,
    ShowThroughput = false,
};
```

### Alle Eigenschaften

| Eigenschaft | Typ | Standard | Beschreibung |
|---|---|---|---|
| `Fill` | `char` | `█` | Zeichen für den gefüllten Bereich |
| `Empty` | `char` | `░` | Zeichen für den leeren Bereich |
| `Left` | `char` | `[` | Linkes Rahmenzeichen |
| `Right` | `char` | `]` | Rechtes Rahmenzeichen |
| `Width` | `int` | `40` | Breite des Balkens in Zeichen |
| `ShowPercent` | `bool` | `true` | Prozentzahl anzeigen |
| `ShowEta` | `bool` | `true` | Geschätzte Restzeit anzeigen |
| `ShowThroughput` | `bool` | `false` | Durchsatz (Items/Sekunde) anzeigen |

---

## ETA-Berechnung

Die ETA wird auf Basis der bisherigen Durchschnittsgeschwindigkeit berechnet:

```
ETA = vergangene_Zeit / aktueller_Anteil × verbleibender_Anteil
```

Die ETA wird nur angezeigt wenn:
- `ShowEta = true`
- Der aktuelle Wert > 0 (damit eine sinnvolle Rate berechnet werden kann)
- Der aktuelle Wert < `total` (bei 100% gibt es keine verbleibende Zeit)

```
  ETA 0m45s    ← unter einer Stunde
  ETA 1h23m    ← ab einer Stunde
```

---

## Throughput

Wenn `ShowThroughput = true`, wird die Verarbeitungsrate rechts angezeigt:

```
  Importiere   [████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  31%  ETA 1m12s  45.2/s
  Importiere   [████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░]  31%  ETA 1m12s  1.5k/s
```

Die Rate wird automatisch skaliert: unter 1.000 als `x.x/s`, ab 1.000 als `x.xk/s`.

---

## Mehrere ProgressBars gleichzeitig

Jede `ProgressBar`-Instanz reserviert beim Erstellen ihre eigene Terminal-Zeile. Mehrere parallele Instanzen sind möglich:

```csharp
CK.Section("Parallele Downloads");

var pb1 = new ProgressBar(100, "Datei 1.zip");
var pb2 = new ProgressBar(100, "Datei 2.zip");
var pb3 = new ProgressBar(100, "Datei 3.zip");

await Task.WhenAll(
    DownloadAsync("1.zip", pb1),
    DownloadAsync("2.zip", pb2),
    DownloadAsync("3.zip", pb3)
);

pb1.Complete("✓"); pb2.Complete("✓"); pb3.Complete("✓");
pb1.Dispose(); pb2.Dispose(); pb3.Dispose();
```

> **Hinweis:** Bei parallelen Instanzen `using var` vermeiden, da die Dispose-Reihenfolge bei Exceptions nicht garantiert ist. Stattdessen explizit `Dispose()` in einem `finally`-Block aufrufen.

---

## Häufige Fehler

### ProgressBar wird nach `Complete()` noch aktualisiert

```csharp
// ✗ Falsch: Complete() wird nie aufgerufen
using var pb = new ProgressBar(100, "Laden");
for (int i = 0; i <= 100; i++) pb.Report(i);
// Dispose() rendert nur den aktuellen Stand, kein ✓

// ✓ Richtig
using var pb = new ProgressBar(100, "Laden");
for (int i = 0; i <= 100; i++) pb.Report(i);
pb.Complete("Fertig!");
```

### Label zu lang

Das Label wird intern auf 20 Zeichen gepaddet. Längere Labels werden nicht abgeschnitten, schieben aber den Balken nach rechts.

```csharp
// ✓ Kurz halten für beste Darstellung
new ProgressBar(100, "Download")       // gut
new ProgressBar(100, "Lade Pakete")    // gut
new ProgressBar(100, "Sehr langer Beschreibungstext der den Balken verschiebt")  // suboptimal
```

→ Weiter: [Spinner](Spinner)
