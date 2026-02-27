# ConsoleKit Wiki

Willkommen in der ConsoleKit-Dokumentation. Hier findest du alles was du brauchst — vom ersten `dotnet add package` bis hin zu fortgeschrittenen Themes und Thread-Safety-Details.

---

## 🗺️ Navigation

### Erste Schritte
| Seite | Inhalt |
|---|---|
| [Installation & Quickstart](Installation-und-Quickstart) | Paket einbinden, erste Ausgabe, `CK` vs. direkte Nutzung |
| [Architektur & Konzepte](Architektur-und-Konzepte) | Wie ConsoleKit aufgebaut ist und warum |

### Features
| Seite | Inhalt |
|---|---|
| [Themes](Themes) | Eingebaute Themes, eigenes Theme erstellen, dynamisch wechseln |
| [Ausgabe & Formatierung](Ausgabe-und-Formatierung) | Header, Sections, Statusmeldungen, KeyValue, Separator |
| [ProgressBar](ProgressBar) | Fortschrittsbalken, Stile, ETA, Throughput, `IProgress<int>` |
| [Spinner](Spinner) | Animierter Spinner, Stile, Label aktualisieren |
| [StepTracker](StepTracker) | Mehrstufige Pipelines live visualisieren |
| [Tabellen](Tabellen) | Fluent Table Builder, generische Zeilen, Optionen |
| [Prompts & Eingabe](Prompts-und-Eingabe) | Ask, AskInt, AskPassword, Confirm, Select, MultiSelect |

### Fortgeschritten
| Seite | Inhalt |
|---|---|
| [Thread-Safety](Thread-Safety) | Wie Synchronisierung intern funktioniert |
| [API-Referenz](API-Referenz) | Vollständige Übersicht aller öffentlichen Typen und Methoden |
| [Changelog](Changelog) | Versionshistorie und Breaking Changes |
| [FAQ](FAQ) | Häufig gestellte Fragen |

---

## 🚀 In 60 Sekunden loslegen

```bash
dotnet add package ConsoleKit
```

```csharp
using ConsoleKit;

CK.Header("Meine App", "v1.0");
CK.Ok("Bereit!");

using var pb = CK.Progress(100, "Lade Daten");
for (int i = 0; i <= 100; i++) { pb.Report(i); Thread.Sleep(20); }
pb.Complete("Fertig!");
```

→ Mehr Details: [Installation & Quickstart](Installation-und-Quickstart)

---

## 📦 Paketinformationen

| | |
|---|---|
| **NuGet-ID** | `ConsoleKit` |
| **Zielframework** | .NET 8.0+ |
| **Abhängigkeiten** | keine |
| **Lizenz** | MIT |
| **Quellcode** | [github.com/yourname/ConsoleKit](https://github.com/yourname/ConsoleKit) |
