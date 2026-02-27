# FAQ — Häufig gestellte Fragen

---

## Installation & Kompatibilität

**Welche .NET-Versionen werden unterstützt?**

.NET 8.0 und höher. .NET Framework und .NET Core vor 8.0 werden nicht unterstützt, da ConsoleKit moderne C#-Features wie `init`-Properties, `record`-Typen und Collection Expressions verwendet.

---

**Funktioniert ConsoleKit in einem Docker-Container / CI-Umgebung?**

Ja, mit Einschränkungen. Viele CI-Systeme (GitHub Actions, GitLab CI) unterstützen keine Cursor-Positionierung. `ProgressBar` und `Spinner` können in diesen Umgebungen fehlerhaft aussehen oder Exceptions werfen (werden intern abgefangen).

Für CI empfehlen wir einfache Statusmeldungen:

```csharp
bool isCI = !string.IsNullOrEmpty(Environment.GetEnvironmentVariable("CI"));

if (isCI)
{
    CK.Info("Starte Verarbeitung…");
    await DoWorkAsync();
    CK.Ok("Abgeschlossen.");
}
else
{
    using var spin = CK.Spin("Verarbeite…");
    await DoWorkAsync();
    spin.Complete("Abgeschlossen.");
}
```

---

**Warum fehlen Farben in meinem Terminal?**

Mögliche Ursachen:
1. Das Terminal unterstützt keine ANSI-Farbcodes (z.B. alte Windows-Konsole ohne VT-Aktivierung)
2. Die Ausgabe wird in eine Datei umgeleitet (`> output.txt`)
3. Ein `HighContrast`-Theme ist aktiv

Für nicht-farbfähige Terminals empfehlen wir `ConsoleTheme.HighContrast`.

---

## ProgressBar & Spinner

**Der Fortschrittsbalken springt oder flackert.**

Ursachen können sein:
- Andere Code-Stellen nutzen direkt `Console.Write` und stören die Cursor-Position
- Mehrere `ProgressBar`-Instanzen wurden ohne ausreichend Abstand erstellt
- Das Terminal wurde während der Laufzeit verkleinert

Lösung: Alle Ausgaben über `ConsoleWriter`/`CK` machen, nie direkt `Console.Write` mischen.

---

**`ProgressBar` zeigt nach `Complete()` immer noch Animationen.**

Das passiert wenn `Dispose()` vor `Complete()` aufgerufen wird (z.B. der `using`-Block endet bevor `Complete()` erreicht wird). Sicherstellen dass `Complete()` vor dem Ende des `using`-Blocks aufgerufen wird:

```csharp
using var pb = new ProgressBar(100, "Laden");
for (int i = 0; i <= 100; i++) pb.Report(i);
pb.Complete("Fertig!");   // ← Vor dem Ende des using-Blocks
```

---

**Kann ich `ProgressBar` mit `async/await` verwenden?**

Ja. `ProgressBar` und `Spinner` sind thread-safe und können aus asynchronem Code heraus aufgerufen werden:

```csharp
using var pb = new ProgressBar(files.Count, "Verarbeite");

await Parallel.ForEachAsync(files, async (file, ct) =>
{
    await ProcessAsync(file, ct);
    pb.Increment();
});

pb.Complete($"{files.Count} Dateien verarbeitet");
```

---

**Der Spinner zeigt `–` statt dem was ich erwartet habe.**

Das bedeutet `Dispose()` wurde aufgerufen ohne vorheriges `Complete()`, `Fail()` oder `Warn()`. Das ist das gewollte Verhalten (kein falsches `✗` bei normaler Programmbeendigung). Explizit stoppen:

```csharp
using var spin = new Spinner("Arbeite…");
await TuWasAsync();
spin.Complete("Fertig!");   // ← Immer explizit aufrufen
```

---

## Tabellen

**Meine Tabelle ist breiter als das Terminal.**

Zwei Lösungsansätze:
1. `WithMaxColumnWidth(n)` — begrenzt alle Spalten
2. Weniger Spalten anzeigen oder Spalten zusammenführen

```csharp
ConsoleTable.Create("Name", "Beschreibung")
    .WithMaxColumnWidth(40)
    .AddRows(...)
    .Write();
```

---

**Kann ich Spalten rechtsbündig ausrichten?**

Aktuell nicht über die öffentliche API. Zahlenkolumnen werden intern rechtsbündig dargestellt wenn `WithRowNumbers()` aktiv ist. Für eigene Ausrichtung: Werte manuell vorformatieren:

```csharp
.AddRow("Umsatz", $"{value,12:N2} €")
```

---

## Prompts

**`AskDouble` akzeptiert kein Komma als Dezimaltrenner.**

`AskDouble` verwendet `InvariantCulture` — der Dezimaltrenner ist immer ein Punkt. Das ist bewusst für Konsistenz in internationalisierten Umgebungen. Für Komma-Eingabe:

```csharp
// Eigene Variante mit CurrentCulture
string? raw = CK.Ask("Wert");
if (double.TryParse(raw, NumberStyles.Any, CultureInfo.CurrentCulture, out double val))
    Console.WriteLine($"Eingabe: {val}");
```

---

## Themes & Farben

**Wie erstelle ich ein Theme das von `Default` erbt?**

`ConsoleTheme` hat keine Vererbung — alle Eigenschaften müssen explizit gesetzt werden. Das `Default`-Theme ist die Referenz:

```csharp
// Nur eine Farbe ändern: neues Objekt mit allen Default-Werten plus Überschreibung
var myTheme = new ConsoleTheme
{
    // Alle anderen Werte entsprechen ConsoleTheme.Default
    ProgressFill = ConsoleColor.Magenta,   // nur diese eine ändern
    // Alle anderen explizit setzen oder konsoleweise kopieren
};
```

---

**Kann ich das Theme per Konfigurationsdatei laden?**

ConsoleKit enthält keine eingebaute JSON/YAML-Deserialisierung für Themes. Eine einfache Implementierung:

```csharp
var themeConfig = config.GetSection("ConsoleTheme");
CK.Theme = new ConsoleTheme
{
    Success = Enum.Parse<ConsoleColor>(themeConfig["Success"] ?? "Green"),
    Error   = Enum.Parse<ConsoleColor>(themeConfig["Error"]  ?? "Red"),
    // ...
};
```

---

## Sonstiges

**Kann ich ConsoleKit in einer WPF/WinForms-Anwendung verwenden?**

Nein. ConsoleKit ist ausschließlich für Konsolenanwendungen designed. In GUI-Anwendungen ist kein `Console`-Fenster vorhanden (bzw. es muss explizit allokiert werden), und Cursor-Manipulationen funktionieren nicht.

---

**Gibt es eine async-Version der Prompt-Methoden?**

Nein, und das ist Absicht. `Console.ReadLine()` ist blockierend — eine async-Hülle würde einen Thread-Pool-Thread blockieren ohne echten Vorteil. Prompts sollten auf dem Hauptthread des CLI-Tools aufgerufen werden.

---

**Wie kann ich die Ausgabe in Tests überprüfen?**

```csharp
// Console.Out umleiten
var writer = new StringWriter();
Console.SetOut(writer);

CK.Ok("Test bestanden");

string output = writer.ToString();
Assert.Contains("Test bestanden", output);

// Zurücksetzen
Console.SetOut(new StreamWriter(Console.OpenStandardOutput()));
```

---

Weitere Fragen? → [Discussions auf GitHub](https://github.com/yourname/ConsoleKit/discussions)
