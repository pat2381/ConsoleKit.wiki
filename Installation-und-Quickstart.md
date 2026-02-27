# Installation & Quickstart

## Installation

### .NET CLI

```bash
dotnet add package ConsoleKit
```

### PackageReference (`.csproj`)

```xml
<PackageReference Include="ConsoleKit" Version="1.0.0" />
```

### Package Manager Console (Visual Studio)

```powershell
Install-Package ConsoleKit
```

**Voraussetzungen:** .NET 8.0 SDK oder höher. Keine weiteren Abhängigkeiten.

---

## Die `CK`-Klasse — empfohlener Einstiegspunkt

ConsoleKit stellt alle Funktionen über eine statische Facade-Klasse `CK` bereit. Ein einziges `using` genügt:

```csharp
using ConsoleKit;

CK.Header("Meine App", "Version 1.0.0");
CK.Ok("Anwendung gestartet");
```

`CK` ist ein dünner Delegator — jede Methode ruft intern die zuständige Fachklasse auf. Wer mehr Kontrolle braucht, kann diese Klassen auch direkt nutzen (siehe [Direkte Nutzung](#direkte-nutzung)).

---

## Erstes vollständiges Beispiel

```csharp
using ConsoleKit;
using ConsoleKit.Progress;

// 1. Bildschirm löschen + zentrierte Titelbox
CK.Header("Datei-Importer", "v1.0.0");

// 2. Konfigurationsübersicht
CK.Section("Konfiguration");
CK.KeyValue("Quelle",  "/data/input");
CK.KeyValue("Ziel",    "/data/output");
CK.KeyValue("Format",  "CSV → JSON");

// 3. Benutzerbestätigung
CK.Blank();
bool start = CK.Confirm("Import starten?", defaultYes: true);
if (!start)
{
    CK.Warn("Abgebrochen.");
    return;
}

// 4. Fortschritt anzeigen
CK.Section("Verarbeitung");

using var pb = CK.Progress(1000, "Importiere Zeilen", ProgressBarStyle.Smooth);
for (int i = 0; i <= 1000; i++)
{
    pb.Report(i);
    // ... Zeile verarbeiten
}
pb.Complete("1.000 Zeilen importiert");

// 5. Ergebnis
CK.Blank();
CK.Ok("Import erfolgreich abgeschlossen.");
CK.KeyValue("Verarbeitete Zeilen", "1.000");
CK.KeyValue("Fehler",             "0");
CK.KeyValue("Dauer",              "2,3s");

CK.PressAnyKey();
```

---

## Direkte Nutzung ohne Facade

Für mehr Kontrolle können alle Typen direkt importiert werden:

```csharp
using ConsoleKit.Core;
using ConsoleKit.Progress;
using ConsoleKit.Prompts;
using ConsoleKit.Tables;
using ConsoleKit.Themes;

// Theme global setzen
ConsoleWriter.Theme = ConsoleTheme.Retro;

// Ausgabe
ConsoleWriter.WriteHeader("Mein Tool");
ConsoleWriter.WriteSuccess("Bereit!");

// Tabelle
ConsoleTable.Create("Name", "Wert")
    .AddRow("Host", "localhost")
    .Write();

// Eingabe
string name = Prompt.AskRequired("Dein Name");
```

`CK` und die direkten Klassen sind vollständig austauschbar — sie greifen auf dieselben internen Zustände zu.

---

## Namespaces im Überblick

| Namespace | Inhalt |
|---|---|
| `ConsoleKit` | `CK` — Facade für alles |
| `ConsoleKit.Core` | `ConsoleWriter` — Basis-Ausgabe |
| `ConsoleKit.Themes` | `ConsoleTheme` — Theme-Definitionen |
| `ConsoleKit.Progress` | `ProgressBar`, `ProgressBarStyle`, `Spinner`, `SpinnerStyle`, `StepTracker` |
| `ConsoleKit.Tables` | `ConsoleTable` |
| `ConsoleKit.Prompts` | `Prompt` |

→ Weiter: [Themes](Themes)
