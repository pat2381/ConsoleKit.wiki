# Prompts & Eingabe

Die `Prompt`-Klasse (Shortcut: `CK`) bietet typsichere, validierte Eingabemethoden für alle gängigen Szenarien — Text, Zahlen, Passwörter, Bestätigungen und Menüs.

Alle Methoden blockieren den aufrufenden Thread bis der Nutzer eine Eingabe macht (synchrones I/O — das ist bei interaktiven CLI-Tools der Standard).

---

## Texteingabe

### `Ask(string question, string? defaultValue = null)`

Stellt eine Frage und gibt die Antwort zurück. Bei leerer Eingabe (nur Enter) wird `defaultValue` zurückgegeben — oder `null` wenn kein Default gesetzt ist.

```csharp
string? name = CK.Ask("Dein Name");
// → null wenn nur Enter

string? host = CK.Ask("Hostname", defaultValue: "localhost");
// → "localhost" wenn nur Enter
```

```
  ▶ Hostname [localhost]: _
```

### `AskRequired(string question)`

Wie `Ask`, aber wiederholt die Frage solange bis eine nicht-leere Antwort gegeben wird.

```csharp
string email = CK.AskRequired("E-Mail-Adresse");
string pfad  = CK.AskRequired("Pfad zur Konfigurationsdatei");
```

```
  ▶ E-Mail-Adresse: _
  ✗  This field is required.
  ▶ E-Mail-Adresse: alice@example.com _
```

---

## Zahlen

### `AskInt(string question, int? min, int? max, int? def)`

Fragt nach einem Integer. Wiederholt sich bei:
- Nicht-numerischer Eingabe
- Wert außerhalb des erlaubten Bereichs

```csharp
int port    = CK.AskInt("Port",       min: 1,    max: 65535, def: 8080);
int timeout = CK.AskInt("Timeout (s)", min: 1,   max: 300,   def: 30);
int anzahl  = CK.AskInt("Anzahl",      min: 1);   // nur Minimum
int stufe   = CK.AskInt("Log-Stufe",   max: 5);   // nur Maximum
int wert    = CK.AskInt("Wert");                  // keine Einschränkung
```

```
  ▶ Port (1–65535) [8080]: 99999
  ✗  Maximum value is 65535.
  ▶ Port (1–65535) [8080]: abc
  ✗  Please enter a valid integer.
  ▶ Port (1–65535) [8080]: _
  → 8080 (Default)
```

### `AskDouble(string question, double? min, double? max, double? def)`

Wie `AskInt`, aber für Dezimalzahlen. Verwendet `InvariantCulture` — **Punkt** als Dezimaltrenner.

```csharp
double rate     = CK.AskDouble("Zinssatz (%)", min: 0.0, max: 100.0, def: 3.5);
double faktor   = CK.AskDouble("Skalierungsfaktor", min: 0.1);
double schwelle = CK.AskDouble("Schwellenwert");
```

```
  ▶ Zinssatz (%) (0–100) [3.5]: 2.75
```

---

## Passwort

### `AskPassword(string question = "Password")`

Liest eine Passworteingabe ohne Echoing. Jedes Zeichen wird als `*` angezeigt. Backspace funktioniert.

```csharp
string passwort    = CK.AskPassword("Datenbankpasswort");
string apiKey      = CK.AskPassword("API-Schlüssel");
string masterPass  = CK.AskPassword("Master-Passwort");
```

```
  ▶ Datenbankpasswort: ********_
```

> **Hinweis:** Das Passwort wird als `string` zurückgegeben. Für hochsicherheitskritische Szenarien sollte `SecureString` oder direkte `char[]`-Verarbeitung erwogen werden — ConsoleKit deckt den typischen CLI-Anwendungsfall ab.

---

## Bestätigung

### `Confirm(string question, bool defaultYes = false)`

Stellt eine Ja/Nein-Frage. Der Default-Wert wird durch Großschreibung angezeigt.

```csharp
bool loeschen = CK.Confirm("Alle Dateien löschen?");
// [y/N] → Standard: Nein

bool weiter = CK.Confirm("Deployment fortsetzen?", defaultYes: true);
// [Y/n] → Standard: Ja
```

```
  ▶ Alle Dateien löschen? [y/N]: _        → false (Standard)
  ▶ Deployment fortsetzen? [Y/n]: n       → false
  ▶ Deployment fortsetzen? [Y/n]: yes     → true
```

Akzeptierte Eingaben: `y`, `yes`, `n`, `no` (Groß-/Kleinschreibung egal). Leere Eingabe übernimmt den Default.

---

## Auswahlmenüs

### `Select(string title, params string[] options)`

Zeigt ein nummeriertes Menü und gibt den **0-basierten Index** der Wahl zurück.

```csharp
int wahl = CK.Select("Ziel-Umgebung",
    "Development",
    "Staging",
    "Production");

string[] umgebungen = ["dev", "staging", "prod"];
string env = umgebungen[wahl];
```

```
  ──────────────────────────────────────
  Ziel-Umgebung
  ──────────────────────────────────────
  [1]  Development
  [2]  Staging
  [3]  Production

  ▶ Choose (1–3): _
```

### `MultiSelect(string title, params string[] options)`

Mehrfachauswahl — Eingabe als kommagetrennte Nummern oder `all`. Gibt ein sortiertes `int[]` der 0-basierten Indizes zurück.

```csharp
int[] auswahl = CK.MultiSelect("Aktiviere Features",
    "Authentifizierung",
    "Logging",
    "Caching",
    "Rate Limiting",
    "Metriken");

string[] features = ["auth", "logging", "caching", "rate-limiting", "metrics"];
var aktiv = auswahl.Select(i => features[i]);
```

```
  [1]  Authentifizierung
  [2]  Logging
  [3]  Caching
  [4]  Rate Limiting
  [5]  Metriken

  →  Enter comma-separated numbers, e.g. 1,3,4  or 'all'
  ▶ Selection: 1,3,5
  → int[] { 0, 2, 4 }
```

Duplikate werden automatisch entfernt, die Reihenfolge ist immer aufsteigend nach Index.

---

## Pause

### `PressAnyKey(string message = "Press any key to continue…")`

Wartet auf beliebige Taste ohne Echoing.

```csharp
CK.PressAnyKey();
CK.PressAnyKey("Drücke eine Taste um fortzufahren…");
CK.PressAnyKey("[ Enter zum Beenden ]");
```

---

## Vollständiges Eingabe-Beispiel

```csharp
CK.Header("Datenbank-Migrationstool");

CK.Section("Verbindung");
string host = CK.Ask("Hostname", "localhost") ?? "localhost";
int    port = CK.AskInt("Port", min: 1, max: 65535, def: 5432);
string user = CK.AskRequired("Benutzername");
string pass = CK.AskPassword("Passwort");

CK.Section("Optionen");
int batchSize = CK.AskInt("Batch-Größe", min: 100, max: 10000, def: 1000);

int[] extras = CK.MultiSelect("Zusätzliche Optionen",
    "Verbose-Logging",
    "Dry-Run (keine Änderungen)",
    "Backup vor Migration");

bool dryRun = extras.Contains(1);
bool backup = extras.Contains(2);

CK.Blank();
CK.KeyValue("Ziel",       $"{user}@{host}:{port}");
CK.KeyValue("Batch-Größe", batchSize.ToString());
CK.KeyValue("Dry-Run",    dryRun ? "ja" : "nein");
CK.KeyValue("Backup",     backup ? "ja" : "nein");

CK.Blank();
if (!CK.Confirm("Migration starten?"))
{
    CK.Warn("Abgebrochen.");
    return;
}
```

→ Weiter: [Thread-Safety](Thread-Safety)
