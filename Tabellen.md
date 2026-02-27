# Tabellen

`ConsoleTable` ist ein Fluent Builder für Tabellen mit Unicode Box-Drawing-Zeichen. Spaltenbreiten werden automatisch aus dem Inhalt berechnet und können optional auf eine maximale Breite begrenzt werden.

---

## Grundlegende Verwendung

```csharp
using ConsoleKit.Tables;

ConsoleTable.Create("Name", "Stadt", "Punkte")
    .WithTitle("Rangliste")
    .WithRowNumbers()
    .AddRow("Alice Müller",  "Berlin",  "98")
    .AddRow("Bob Schneider", "Hamburg", "87")
    .AddRow("Clara Fischer", "München", "93")
    .Write();
```

```
  Rangliste
  ╔════╦═══════════════╦═══════════╦════════╗
  ║ #  ║ Name          ║ Stadt     ║ Punkte ║
  ╠════╬═══════════════╬═══════════╬════════╣
  ║  1 ║ Alice Müller  ║ Berlin    ║ 98     ║
  ╟────╫───────────────╫───────────╫────────╢
  ║  2 ║ Bob Schneider ║ Hamburg   ║ 87     ║
  ╟────╫───────────────╫───────────╫────────╢
  ║  3 ║ Clara Fischer ║ München   ║ 93     ║
  ╚════╩═══════════════╩═══════════╩════════╝
```

---

## Einstiegspunkt: `ConsoleTable.Create()`

Alle Spalten werden über `Create()` definiert. Der Factory-Ansatz (statt direktem `new`) ist bewusst gewählt — er liest sich flüssiger in der Kette.

```csharp
// Beide Wege sind identisch:
ConsoleTable.Create("Name", "Wert").Write();
CK.Table("Name", "Wert").Write();
```

---

## Fluent-Konfiguration

### `WithTitle(string title)`

Zeigt eine Überschrift über der Tabelle in der Theme-Farbe `SectionTitle`.

```csharp
.WithTitle("Server-Übersicht")
```

### `WithRowNumbers(bool show = true)`

Fügt eine `#`-Spalte mit laufenden Nummern als erste Spalte ein.

```csharp
.WithRowNumbers()          // aktivieren
.WithRowNumbers(false)     // deaktivieren
```

### `WithAlternateRows(bool alt = true)`

Färbt gerade und ungerade Zeilen abwechselnd in `TableRow` und `TableAlt`. Standardmäßig aktiviert.

```csharp
.WithAlternateRows()       // Standard: ein
.WithAlternateRows(false)  // Alternating ausschalten
```

### `WithMaxColumnWidth(int maxWidth)`

Begrenzt alle Spalten auf maximal `maxWidth` Zeichen. Längere Werte werden mit `…` abgeschnitten.

```csharp
.WithMaxColumnWidth(25)    // kein Wert darf breiter als 25 Zeichen sein
```

Sinnvoll wenn Daten mit variablen Längen (Beschreibungen, URLs, Fehlermeldungen) tabelliert werden.

---

## Zeilen hinzufügen

### `AddRow(params string[])`

Einzelne Zeile als String-Array. Fehlende Spalten werden mit leerem String aufgefüllt, überschüssige ignoriert.

```csharp
.AddRow("Alice", "Berlin", "98")
.AddRow("Bob")              // Stadt und Punkte bleiben leer
```

### `AddRows(IEnumerable<string[]>)`

Mehrere Zeilen auf einmal:

```csharp
var daten = new[]
{
    new[] { "Alice", "Berlin",  "98" },
    new[] { "Bob",   "Hamburg", "87" },
};
.AddRows(daten)
```

### `AddRows<T>(IEnumerable<T>, params Func<T, string>[])`

Typsichere Variante mit Selector-Lambdas. Jeder Selektor entspricht einer Spalte in der Reihenfolge der `Create()`-Header.

```csharp
var users = await db.Users.OrderBy(u => u.Name).ToListAsync();

ConsoleTable.Create("ID", "Name", "E-Mail", "Registriert", "Status")
    .WithMaxColumnWidth(30)
    .AddRows(users,
        u => u.Id.ToString(),
        u => u.FullName,
        u => u.Email,
        u => u.CreatedAt.ToString("dd.MM.yyyy"),
        u => u.IsActive ? "Aktiv" : "Inaktiv")
    .Write();
```

---

## Leere Tabellen

Wenn keine Zeilen vorhanden sind, zeigt `Write()` eine Tabelle mit `(no data)`:

```
  ╔══════╦═════════╗
  ║ Name ║ Wert    ║
  ╠══════╬═════════╣
  ║ (no data)      ║
  ╚══════╩═════════╝
```

---

## Box-Drawing-Zeichen

ConsoleTable verwendet konsistente Unicode Box-Drawing-Zeichen:

| Bereich | Zeichen | Verwendung |
|---|---|---|
| Äußerer Rahmen | `╔╦╗`, `╠╬╣`, `╚╩╝`, `║`, `═` | Obere/untere Rahmenlinie, Kopfzeilen-Trenner |
| Innere Trennlinien | `╟╫╢`, `─` | Trennlinien zwischen Datenzeilen |

Diese Kombination aus doppelten Außenlinien und einfachen Innenlinien gibt der Tabelle optische Tiefe ohne überladen zu wirken.

---

## Praktische Beispiele

### Konfigurationsübersicht

```csharp
ConsoleTable.Create("Einstellung", "Wert", "Quelle")
    .WithTitle("Aktive Konfiguration")
    .AddRow("Host",        config.Host,    "appsettings.json")
    .AddRow("Port",        config.Port.ToString(), "Umgebungsvariable")
    .AddRow("Log-Level",   config.LogLevel, "Standard")
    .AddRow("Max Workers", config.Workers.ToString(), "appsettings.json")
    .Write();
```

### Prozessliste

```csharp
var processes = Process.GetProcesses()
    .OrderByDescending(p => p.WorkingSet64)
    .Take(10);

ConsoleTable.Create("PID", "Name", "RAM (MB)", "CPU-Zeit")
    .WithTitle("Top 10 Prozesse nach RAM")
    .WithRowNumbers()
    .WithMaxColumnWidth(30)
    .AddRows(processes,
        p => p.Id.ToString(),
        p => p.ProcessName,
        p => (p.WorkingSet64 / 1024 / 1024).ToString("N0"),
        p => p.TotalProcessorTime.ToString(@"mm\:ss"))
    .Write();
```

### Fehlerprotokoll

```csharp
ConsoleTable.Create("Zeit", "Level", "Nachricht")
    .WithTitle("Letzte Fehler")
    .WithAlternateRows(false)
    .WithMaxColumnWidth(60)
    .AddRows(logs.Where(l => l.Level >= LogLevel.Warning),
        l => l.Timestamp.ToString("HH:mm:ss"),
        l => l.Level.ToString(),
        l => l.Message)
    .Write();
```

→ Weiter: [Prompts & Eingabe](Prompts-und-Eingabe)
