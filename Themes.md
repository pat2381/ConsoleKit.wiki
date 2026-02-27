# Themes

Das Theme-System ist das Herzstück von ConsoleKit. Statt `ConsoleColor`-Werte überall im Code zu verteilen, werden alle Farben zentral in einem `ConsoleTheme`-Objekt definiert.

---

## Eingebaute Themes

### `ConsoleTheme.Default`

Cyan- und Blau-Töne auf dunklem Hintergrund. Optimiert für moderne Terminals (Windows Terminal, iTerm2, GNOME Terminal).

```csharp
CK.Theme = ConsoleTheme.Default;
```

```
  ══════════════════════════════════════
            MEINE APP  v1.0
  ══════════════════════════════════════

  ✓  Erfolg                        ← Grün
  ✗  Fehler                        ← Rot
  ⚠  Warnung                       ← Gelb
  ℹ  Info                          ← Cyan
  →  Gedämpft                      ← Dunkelgrau
```

### `ConsoleTheme.Retro`

Klassisches Grün-auf-Schwarz. Für alle die ihr Terminal wie ein Raumschiff-Computer aussehen lassen wollen.

```csharp
CK.Theme = ConsoleTheme.Retro;
```

### `ConsoleTheme.HighContrast`

Maximaler Kontrast, nur Weiß und Grau. Geeignet für Barrierefreiheit und Terminals ohne Farbunterstützung.

```csharp
CK.Theme = ConsoleTheme.HighContrast;
```

---

## Eigenes Theme erstellen

`ConsoleTheme` ist eine `sealed class` mit `init`-Eigenschaften — alle 16 Farbrollen können individuell gesetzt werden. Nicht gesetzte Eigenschaften verwenden automatisch die Werte aus `ConsoleTheme.Default`.

```csharp
using ConsoleKit.Themes;

CK.Theme = new ConsoleTheme
{
    // Struktur
    Header       = ConsoleColor.White,
    Separator    = ConsoleColor.DarkGray,
    SectionTitle = ConsoleColor.Blue,

    // Statusmeldungen
    Success      = ConsoleColor.Green,
    Error        = ConsoleColor.Red,
    Warning      = ConsoleColor.DarkYellow,
    Info         = ConsoleColor.Blue,
    Muted        = ConsoleColor.DarkGray,
    Highlight    = ConsoleColor.Magenta,

    // Fortschritt
    Progress     = ConsoleColor.DarkBlue,
    ProgressFill = ConsoleColor.Blue,

    // Prompts
    Prompt       = ConsoleColor.White,
    MenuOption   = ConsoleColor.DarkYellow,

    // Tabellen
    TableHeader  = ConsoleColor.Blue,
    TableRow     = ConsoleColor.Gray,
    TableAlt     = ConsoleColor.DarkGray,
};
```

---

## Farbrollen — Referenz

| Eigenschaft | Verwendung | Default |
|---|---|---|
| `Header` | Text in `CK.Header()` | `White` |
| `Separator` | Trennlinien und Tabellenrahmen | `DarkGray` |
| `SectionTitle` | Titel in `CK.Section()` | `Cyan` |
| `Success` | `CK.Ok()`, 100%-Prozentzahl | `Green` |
| `Error` | `CK.Error()`, Spinner `Fail()` | `Red` |
| `Warning` | `CK.Warn()`, Spinner `Warn()` | `Yellow` |
| `Info` | `CK.Info()` | `Cyan` |
| `Muted` | `CK.Muted()`, Zähler in ProgressBar | `DarkGray` |
| `Highlight` | `CK.Highlight()` | `Magenta` |
| `Progress` | ProgressBar-Label und Rahmen, Spinner-Animation | `DarkCyan` |
| `ProgressFill` | Gefüllter Teil des Fortschrittsbalkens | `Cyan` |
| `Prompt` | Eingabeaufforderung `▶ Frage:` | `White` |
| `MenuOption` | Nummern `[1]` in Auswahlmenüs | `Yellow` |
| `TableHeader` | Kopfzeile der Tabelle | `Cyan` |
| `TableRow` | Ungerade Datenzeilen | `Gray` |
| `TableAlt` | Gerade Datenzeilen (Alternating) | `DarkGray` |

---

## Theme zur Laufzeit wechseln

Das Theme kann jederzeit geändert werden. Alle folgenden Ausgaben verwenden dann das neue Theme:

```csharp
CK.Header("Setup-Assistent");

int choice = CK.Select("Farbschema wählen",
    "Standard (Blau/Cyan)",
    "Retro (Grün)",
    "Hoher Kontrast");

CK.Theme = choice switch
{
    1 => ConsoleTheme.Retro,
    2 => ConsoleTheme.HighContrast,
    _ => ConsoleTheme.Default,
};

CK.Ok($"Theme gesetzt.");
```

---

## Hinweise

- **`ConsoleTheme` ist ein Referenztyp** — bei Zuweisung an `CK.Theme` wird das Objekt direkt referenziert, keine Kopie erstellt
- **Thread-Safety:** `CK.Theme` (bzw. `ConsoleWriter.Theme`) ist eine einfache Eigenschaft ohne Lock. Theme-Wechsel sollten vor dem Start von `ProgressBar`- und `Spinner`-Instanzen erfolgen
- **`null`-Schutz:** `ConsoleWriter.Theme = null` fällt automatisch auf `ConsoleTheme.Default` zurück

→ Weiter: [Ausgabe & Formatierung](Ausgabe-und-Formatierung)
