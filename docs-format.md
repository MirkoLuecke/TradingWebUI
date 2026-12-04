# Datenformat der Freigabemaske

Der Learner schreibt am Ende jedes Abendlaufs (vor Commit und Push) sechs JSON-Dateien in den Ordner
`premarket-short-data/maske/` des Repos `OptionScanner`. Die Freigabemaske (`index.html`) liest nur diese Dateien und
die Konfigurationsdateien selbst (Bausteine, Fassungen, Handels-Strategie). Die Dateien sind auch ohne Maske lesbar.

## Allgemeine Regeln

- Kodierung UTF-8, eingerückt (2 oder 4 Leerzeichen, Jackson `INDENT_OUTPUT`), Feldnamen deutsch in camelCase ohne
  Umlaute. Texte dürfen Umlaute enthalten.
- Jede Datei ist ein JSON-Objekt. Erstes Feld ist immer `erstellt`.
- Typen:
  - **Zeitpunkt**: ISO-8601 mit Offset, z. B. `"2026-12-04T22:41:07+01:00"` oder `"2026-12-04T13:42:10Z"`
    (Jackson: `Instant` bzw. `OffsetDateTime`, `WRITE_DATES_AS_TIMESTAMPS` aus).
  - **Tag**: `"2026-12-04"` (Handelstag New York, `LocalDate`).
  - **USD**: Zahl, Gewinn positiv, Verlust negativ, auf 2 Nachkommastellen gerundet.
  - **Prozent**: Zahl, `12` bedeutet 12 %.
  - **Seite**: `"SHORT"` oder `"LONG"`.
  - **Punkte**: Zahl (Punktesystem der Kursbereiche), eine Nachkommastelle reicht.
- Fehlt ein Wert, steht `null` (nicht weglassen). Leere Listen sind `[]`.
- **Pfade von Konfigurationsdateien** sind relativ zum Konfigurationsordner
  `premarket-short-learner/src/main/resources/config/` und nutzen `/`, z. B. `bausteine/Prefunded Warrants.txt` oder
  `_26-12-04_prompt-3-bewertung-03.txt`. Die Maske setzt den Ordner davor.
- Alle Listen sind in der angegebenen Reihenfolge sortiert; die Maske sortiert nicht selbst um.
- Ein Feld, das die Maske nicht kennt, ignoriert sie. Neue Felder dürfen also hinzukommen.

Gemeinsame Bausteine der Dateien:

```text
Gruppe       = { "faelle": int, "mittelPunkte": Zahl | null }          // wie BausteinPruefungState.Gruppe
Bilanz       = { "trades": int, "ausgefuehrt": int, "imGewinn": int, "gewinnUsd": USD }
Bereich      = { "von": Prozent, "bis": Prozent }                      // relativ zum Ausgangskurs, z. B. +18 … +35
```

`Bilanz.trades` = Fälle mit Order, `ausgefuehrt` = Limit erreicht, `imGewinn` = ausgeführt mit `gewinnUsd > 0`,
`gewinnUsd` = Summe der ausgeführten Orders. Fälle mit Handelsstopp (Ergebnis unbekannt) zählen in keiner Bilanz.

---

## 1. `status.json`

Überblick über den Abendlauf und die Fälle des Tages (ersetzt die Status-Mail).

| Feld | Typ | Bedeutung |
|---|---|---|
| `erstellt` | Zeitpunkt | Ende des Schreibens |
| `handelstag` | Tag | Handelstag des Abendlaufs |
| `einsatzUsd` | Zahl | `tradeSim.stakeUsd` (10000) |
| `zahlen` | Objekt | siehe unten |
| `offeneVorschlaege` | Objekt | Zahl offener Vorschläge je Art, siehe unten |
| `fehler` | Liste | Fehler des Abendlaufs und des Morgens, leer = keine |
| `schritte` | Liste | Schritte des Abendlaufs in Reihenfolge |
| `optimierer` | Objekt \| null | letzter Optimierer-Lauf dieses Abends; null, wenn keiner lief |
| `faelleHeute` | Liste | Fälle des Handelstags, sortiert nach Entscheidungszeit |

`zahlen`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `faelleHeute` | int | gespeicherte Fälle des Handelstags |
| `faelleGesamt` | int | alle gespeicherten Fälle |
| `faelleGemessen` | int | Fälle mit Messung (zählen für Tests) |
| `faelleFehler` | int | Fälle ohne Analyse (FAILED) gesamt |
| `faelleHandelsstopp` | int | Fälle ohne Schlusskurs gesamt |
| `faelleVorboerseUnpassend` | int | Fälle, deren Kerzen der Vorbörse nicht zum Ausgangskurs passen (z. B. Split): Vorbörsen-Methoden nicht anwendbar |
| `tradesHeute` | int | Handelsentscheidungen „Trade“ heute |
| `gewinnHeuteUsd` | USD | Echter Handel heute |
| `gewinnGesamtUsd` | USD | Echter Handel seit Beginn |

`offeneVorschlaege`: `{ "bausteine": int, "entfernen": int, "fassungen": int, "strategie": int, "gesamt": int }`
(`bausteine` = neue und geänderte Bausteine, `entfernen` = Hinweisdateien `_yy-MM-dd_entfernen_*`, `fassungen` =
Prompt-Fassungen, `strategie` = Handels-Strategie).

`fehler[]`: `{ "zeit": Zeitpunkt, "schritt": Text, "text": Text }`, z. B. `"schritt": "Nach-Analyse"`; Probleme der
freigegebenen Strategie-Datei mit `"schritt": "Handels-Strategie"` (ihre Seite handelt dann nicht).

`schritte[]`: `{ "name": Text, "ergebnis": "ok" | "fehler" | "uebersprungen", "text": Text | null }`, Namen wie im
Abendlauf in dieser Reihenfolge: „Messung“, „Handels-Simulation“, „Nach-Analyse“, „Baustein-Pruefung“, „Status“,
„Optimierer“, „Pruefer“ (der Learner schreibt Texte in ASCII-Umschreibung, ae/oe/ue).

`optimierer`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `lauf` | Text | Name des Laufs (`OptimizerRun`), z. B. „Baustein-gegen-Schwäche“ |
| `ergebnis` | Text | Kurztext: „Vorschlag: <datei>“, wenn der Lauf eine Vorschlagsdatei schrieb, sonst der Betreff seiner Ergebnis-Mail ohne Uhrzeit, z. B. „Baustein-gegen-Schwaeche ohne Baustein“ |
| `datei` | Text \| null | geschriebene Vorschlagsdatei (Pfad im Konfigurationsordner) |
| `naechsterLauf` | Text \| null | Name des nächsten Laufs im Zyklus |

`faelleHeute[]`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | Text | Fall-Id |
| `symbol` | Text | Aktie |
| `zustand` | Text | „gemessen“, „Handelsstopp“ (kein Schlusskurs), „ungueltig“ (andere ungueltige Messung), „Fehler“ (Analyse fehlgeschlagen), „ausgenommen“ (binäres Ereignis möglich, nicht bewertet) oder „offen“ (noch nicht gemessen) |
| `bausteine` | Liste Text | zutreffende freigegebene Bausteine |
| `vorschlaege` | Liste Text | zutreffende offene Vorschläge (Namen ohne Präfix) |
| `seite` | Seite \| null | Seite der Analyse |
| `entscheidung` | Text | `TradeDecision.describe()`, z. B. „Short, Limit +12 %, TP 30 %, SL 20 %“ oder „kein Trade: …“ |
| `maximumGeschaetzt` | Bereich \| null | geschätzter Maximum-Bereich |
| `maximumEcht` | Prozent \| null | gemessenes Maximum |
| `schlussGeschaetzt` | Bereich \| null | geschätzter Schluss-Bereich |
| `schlussEcht` | Prozent \| null | gemessener Schluss |
| `punkte` | Punkte \| null | Punkte der Schätzung |
| `ergebnisUsd` | USD \| null | Ergebnis der Order; null ohne Trade oder bei Handelsstopp |

```json
{
  "erstellt": "2026-12-04T22:41:07+01:00",
  "handelstag": "2026-12-04",
  "einsatzUsd": 10000,
  "zahlen": { "faelleHeute": 3, "faelleGesamt": 61, "faelleGemessen": 58, "faelleFehler": 1, "faelleHandelsstopp": 2,
              "faelleVorboerseUnpassend": 0, "tradesHeute": 2, "gewinnHeuteUsd": 460.0, "gewinnGesamtUsd": 4870.0 },
  "offeneVorschlaege": { "bausteine": 2, "entfernen": 1, "fassungen": 2, "strategie": 1, "gesamt": 6 },
  "fehler": [],
  "schritte": [ { "name": "Messung", "ergebnis": "ok", "text": "3 Fälle gemessen" } ],
  "optimierer": { "lauf": "Baustein-gegen-Schwäche", "ergebnis": "Vorschlag: bausteine/_26-12-04_Reverse Split kuerzlich.txt",
                  "datei": "bausteine/_26-12-04_Reverse Split kuerzlich.txt", "naechsterLauf": "Grundprompt-Verbesserung" },
  "faelleHeute": [
    { "id": "2026-12-04_SGRX", "symbol": "SGRX", "zustand": "gemessen", "bausteine": ["Prefunded Warrants"],
      "vorschlaege": [], "seite": "SHORT", "entscheidung": "Short, Limit +12 %, TP 30 %, SL 20 %",
      "maximumGeschaetzt": { "von": 18, "bis": 35 }, "maximumEcht": 27.0,
      "schlussGeschaetzt": { "von": -20, "bis": 5 }, "schlussEcht": -12.4, "punkte": 72.0, "ergebnisUsd": 1420.0 }
  ]
}
```

---

## 2. `bausteine.json`

Ein Eintrag je Baustein-Datei: freigegebene Bausteine, offene Vorschläge (neu oder geändert) und freigegebene Bausteine
mit Entfernen-Hinweis. Quelle: Dateien in `bausteine/`, `BausteinPruefungState` (`baustein-pruefung.json`),
`TradeResults.cases` (Bilanz).

| Feld | Typ | Bedeutung |
|---|---|---|
| `erstellt` | Zeitpunkt | |
| `einsatzUsd` | Zahl | Einsatz je Trade |
| `minFaelle` | int | `ruleMinCases` (Fälle je Gruppe, die eine Prüfung braucht) |
| `bausteine` | Liste | sortiert: erst `vorschlag`, dann `entfernen`, dann `freigegeben`; innerhalb nach `name` (ohne Groß-/Kleinschreibung) |

`bausteine[]`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `name` | Text | Name = Dateiname ohne Präfix und ohne `.txt` |
| `art` | Text | `"vorschlag"` (Datei mit Präfix `_yy-MM-dd_`), `"entfernen"` (freigegeben, Hinweisdatei vorhanden), `"freigegeben"` |
| `datei` | Text | die Datei dieses Eintrags: bei `vorschlag` die Vorschlagsdatei, sonst die freigegebene Datei |
| `geltendeDatei` | Text \| null | nur bei `vorschlag`: die freigegebene Datei gleichen Namens, wenn der Vorschlag einen bestehenden Baustein ändert („aendern“); die Freigabe ersetzt sie. null bei einem neuen Baustein und bei `freigegeben`/`entfernen` |
| `hinweisDatei` | Text \| null | bei `entfernen`: `bausteine/_yy-MM-dd_entfernen_<Name>.txt` |
| `hinweis` | Text \| null | bei `entfernen`: Begründung aus der Hinweisdatei (Klartext) |
| `vorgeschlagenAm` | Tag \| null | Datum aus dem Präfix (Vorschlag bzw. Hinweis) |
| `freigegeben` | Tag \| null | Feld `Freigegeben` der Datei (bei Vorschlägen null) |
| `bedingung` | Text | Feld `Bedingung` |
| `anweisung` | Text \| null | Feld `Anweisung`; null = Baustein ohne Prompt (bestimmt nur, ob gehandelt wird) |
| `begruendung` | Text | Feld `Begruendung` |
| `status` | Text | letzter Status der Baustein-Prüfung, wörtlich aus `Ergebnis.status`: „bestanden“, „durchgefallen“, „trifft nie zu“, „wartet: keine Vergleichsfaelle“, „wartet: 5 von 8 Faellen“ …; „ungeprüft“, wenn es noch kein Ergebnis gibt |
| `naechstePruefung` | Text \| null | erklärender Satz, z. B. „Nächste Prüfung nach 3 weiteren Fällen“ oder „Die Bedingung trifft auf alle 23 Fälle zu. Frage 1 braucht mindestens 8 Fälle, auf die sie nicht zutrifft.“ |
| `frage1` | Objekt \| null | letztes Ergebnis Frage 1 (Auswahl): `{ "test": Gruppe, "vergleich": Gruppe, "ergebnis": "bestanden" \| "durchgefallen" \| "offen" }`; `test` = Fälle, auf die die Bedingung zutrifft, `vergleich` = Fälle, auf die sie nicht zutrifft |
| `frage2` | Objekt \| null | letztes Ergebnis Frage 2 (Prompt): `{ "mit": Gruppe, "ohne": Gruppe, "ergebnis": … }`; null bei Baustein ohne Prompt oder wenn Frage 1 nicht gerechnet wurde |
| `verlauf` | Liste | alle Prüfergebnisse, älteste zuerst: `{ "tag": Tag, "status": Text, "frage1": {test, vergleich} \| null, "frage2": {mit, ohne} \| null, "hinweis": Text \| null }` (wie `BausteinPruefungState.Ergebnis`) |
| `handelsbilanz` | Liste | je Seite eine `Bilanz` mit Feld `seite`; Order der Strategie der Seite (freigegeben, sonst beste der Suche); nur Seiten mit Fällen, `SHORT` vor `LONG` |
| `handelsbilanzHypothetisch` | bool | true bei `vorschlag` („die er gehabt hätte“; Vorschläge handeln nie) |

`frage1.ergebnis`/`frage2.ergebnis`: „offen“, solange die Prüfung wartet oder nicht gerechnet wurde.

```json
{
  "erstellt": "2026-12-04T22:41:07+01:00",
  "einsatzUsd": 10000,
  "minFaelle": 8,
  "bausteine": [
    {
      "name": "Kleiner Float",
      "art": "vorschlag",
      "datei": "bausteine/_26-12-02_Kleiner Float.txt",
      "geltendeDatei": null,
      "hinweisDatei": null,
      "hinweis": null,
      "vorgeschlagenAm": "2026-12-02",
      "freigegeben": null,
      "bedingung": "The free float is below 20 million shares.",
      "anweisung": null,
      "begruendung": "Kleine Floats laufen nach News weiter.",
      "status": "wartet: keine Vergleichsfaelle",
      "naechstePruefung": "Die Bedingung trifft auf alle 23 Fälle zu. Frage 1 braucht mindestens 8 Fälle, auf die sie nicht zutrifft.",
      "frage1": { "test": { "faelle": 23, "mittelPunkte": 49.0 }, "vergleich": { "faelle": 0, "mittelPunkte": null }, "ergebnis": "offen" },
      "frage2": null,
      "verlauf": [ { "tag": "2026-12-04", "status": "wartet: keine Vergleichsfaelle", "frage1": null, "frage2": null, "hinweis": null } ],
      "handelsbilanz": [ { "seite": "SHORT", "trades": 23, "ausgefuehrt": 17, "imGewinn": 10, "gewinnUsd": 880.0 } ],
      "handelsbilanzHypothetisch": true
    }
  ]
}
```

---

## 3. `fassungen.json`

Je Datei-Familie mit Fassungen (`<stamm>-NN.<endung>`) außer der Handels-Strategie (die steht in `strategie.json`): die
geltende Fassung und die offenen Vorschläge.

| Feld | Typ | Bedeutung |
|---|---|---|
| `erstellt` | Zeitpunkt | |
| `familien` | Liste | alle Familien, sortiert nach Prompt-Nummer wie im Konfigurationsordner (`prompt-1-…`, `prompt-2-…`, …, `prompt-11-…`) |

`familien[]`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `stamm` | Text | z. B. `prompt-3-bewertung` |
| `endung` | Text | z. B. `.txt` |
| `titel` | Text | lesbarer Name, z. B. „Prompt 3 – Bewertung“ |
| `geltendeFassung` | int \| null | höchste Nummer ohne Präfix; null, wenn keine existiert |
| `geltendeDatei` | Text \| null | z. B. `prompt-3-bewertung-02.txt` |
| `vorschlaege` | Liste | offene Vorschläge, nach Fassung aufsteigend; leer = keiner |

`vorschlaege[]`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `datei` | Text | z. B. `_26-12-04_prompt-3-bewertung-03.txt` |
| `zielDatei` | Text | Name nach der Freigabe, z. B. `prompt-3-bewertung-03.txt` |
| `fassung` | int | Nummer des Vorschlags |
| `grundlage` | int \| null | Fassung, auf der er beruht („Grundlage: 02“) |
| `grundlageDatei` | Text \| null | Datei der Grundlage |
| `vorgeschlagenAm` | Tag | Datum aus dem Präfix |
| `herkunft` | Text | Optimierer-Lauf oder „von Hand“, z. B. „Grundprompt-Verbesserung“, „Grundprompt-Kuerzung“ (aus `vorschlag-infos.json` im Datenordner, das der Learner beim Schreiben eines Vorschlags fortschreibt; ohne Eintrag „von Hand“) |
| `zusammenfassung` | Text \| null | Zusammenfassung des Optimierers (Klartext) |
| `test` | Objekt \| null | Test gegen die geltende Fassung, siehe unten; bei der Verbesserung auf den Fällen, die der Optimierer nicht sah, bei der Kürzung auf denselben Fällen (`text` sagt es); null ohne Test |

`test`: `{ "faelle": int, "geltend": Kennzahlen, "vorschlag": Kennzahlen, "text": Text | null }` mit
`Kennzahlen = { "mittelPunkte": Punkte | null, "trefferSchlussProzent": Prozent | null, "trefferMaximumProzent": Prozent | null }`.

```json
{
  "erstellt": "2026-12-04T22:41:07+01:00",
  "familien": [
    {
      "stamm": "prompt-3-bewertung", "endung": ".txt", "titel": "Prompt 3 – Bewertung",
      "geltendeFassung": 2, "geltendeDatei": "prompt-3-bewertung-02.txt",
      "vorschlaege": [
        { "datei": "_26-12-04_prompt-3-bewertung-03.txt", "zielDatei": "prompt-3-bewertung-03.txt", "fassung": 3,
          "grundlage": 2, "grundlageDatei": "prompt-3-bewertung-02.txt", "vorgeschlagenAm": "2026-12-04",
          "herkunft": "Grundprompt-Verbesserung", "zusammenfassung": "Schluss-Bereich breiter fassen.",
          "test": { "faelle": 31, "geltend": { "mittelPunkte": 41.2, "trefferSchlussProzent": 61, "trefferMaximumProzent": 70 },
                    "vorschlag": { "mittelPunkte": 46.8, "trefferSchlussProzent": 77, "trefferMaximumProzent": 72 }, "text": null } }
      ]
    }
  ]
}
```

---

## 4. `strategie.json`

Geltende Handels-Strategie, offene Vorschläge und die Ergebnisse der Methoden-Suche (Walk-Forward) je Seite und je
Baustein mit Stabilität.

| Feld | Typ | Bedeutung |
|---|---|---|
| `erstellt` | Zeitpunkt | |
| `einsatzUsd` | Zahl | |
| `geltend` | Strategie \| null | geltende Fassung; null, wenn keine Datei existiert |
| `vorschlaege` | Liste Strategie | offene Vorschläge nach Fassung aufsteigend |
| `walkForward` | Objekt \| null | `{ "suchFaelleBis": Tag, "pruefFaelleAb": Tag, "suchFaelle": int, "pruefFaelle": int, "jeSeite": Liste }`: die Aufteilung der letzten Handels-Simulation. Short und Long werden getrennt aufgeteilt; oben stehen der späteste Stichtag der Suchfälle, der früheste erste Prüftag und die Summen, in `jeSeite` je Seite `{ "seite": Seite, "suchFaelleBis": Tag, "pruefFaelleAb": Tag, "suchFaelle": int, "pruefFaelle": int }`. null, solange keine Seite genug Fälle für die Aufteilung hat |
| `ergebnisse` | Liste | Zeilen der Suche, siehe unten |

`Strategie`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `fassung` | int | Nummer |
| `datei` | Text | z. B. `handels-strategie-01.properties` bzw. `_26-12-04_handels-strategie-02.properties` |
| `zielDatei` | Text \| null | bei Vorschlägen der Name nach der Freigabe |
| `grundlage` | int \| null | bei Vorschlägen die Fassung, auf der er beruht |
| `vorgeschlagenAm` | Tag \| null | bei Vorschlägen |
| `begruendung` | Text \| null | warum vorgeschlagen (Bedingungen von Punkt 6 erfüllt, Zahlen) |
| `seiten` | Objekt | `{ "SHORT": Seite \| null, "LONG": Seite \| null }`, null = für die Seite nichts freigegeben |

`Seite` (einer Strategie):

| Feld | Typ | Bedeutung |
|---|---|---|
| `minEindeutigkeitProzent` | Prozent | `minClarityPercent` |
| `minErwarteteBewegungProzent` | Prozent | `minExpectedMovePercent` |
| `limit` | Methode | Limit |
| `stopLoss` | Methode | Stop-Loss |
| `takeProfit` | Methode \| null | null = ohne Take-Profit |
| `ausstieg` | Text | `09:29`, `09:35`, `10:00`, `15:30` oder `schluss` |
| `faelleBis` | Tag \| null | `casesUntil` |

`Methode`: `{ "methode": Text, "bezug": Text | null, "wert": Zahl, "text": Text }`. `methode` wie in der
Strategie-Datei (`fest`, `vorboersenHoch`, `maxBereich`, `slPasst`, `ueberHoch`, `atr`, `anteilTp`, `gapClose`,
`vielfachesSl`, `schlussBereich`; auf der Long-Seite `vorboersenTief` und `unterTief`), `bezug` bei `ueberHoch` und
`unterTief` (`vorboerse`, `vortag`, `sechsMonate`), sonst null. `text` ist die lesbare Form für die Maske, z. B.
„+1 % ueber Ausgangskurs“, „5 % ueber Hoch 6 Monate“, „Gap-Close“.

`ergebnisse[]` (sortiert nach `pruefung.gewinnUsd` absteigend innerhalb jeder Gruppe; Gruppen in dieser Reihenfolge:
`SHORT` ohne Baustein, `LONG` ohne Baustein, dann je Baustein nach Name, je Baustein erst `SHORT`, dann `LONG`):

| Feld | Typ | Bedeutung |
|---|---|---|
| `seite` | Seite | |
| `baustein` | Text \| null | null = alle Fälle der Seite |
| `kandidat` | Text | `"geltend"` (freigegebene Strategie), `"vorschlag"` (offener Vorschlag) oder `"beste"` (beste Kombination der Suche) |
| `methoden` | Seite | die Kombination (gleiches Format wie oben; `faelleBis` null) |
| `suche` | Bilanz | auf den Suchfällen (ältere zwei Drittel); ohne Aufteilung auf allen Fällen der Gruppe |
| `pruefung` | Bilanz \| null | auf den Prüffällen (neueres Drittel, ungesehen); null ohne Aufteilung |
| `stabilitaet` | Objekt \| null | `{ "abendeInFolge": int, "schwankungUsd": USD \| null, "text": Text }`: seit wie vielen Abenden dieselbe Methoden-Kombination vorn liegt und Standardabweichung ihres Gewinns auf ungesehenen Fällen über diese Abende (aus `strategie-verlauf.json`, null bei nur einem Abend); nur bei `beste` mit Aufteilung |
| `hinweis` | Text \| null | ohne Aufteilung „zu wenige Faelle fuer die Pruefung …“ (dann `pruefung` null); bei `beste` mit Aufteilung das Urteil der Suche |

```json
{
  "erstellt": "2026-12-04T22:41:07+01:00",
  "einsatzUsd": 10000,
  "geltend": {
    "fassung": 1, "datei": "handels-strategie-01.properties", "zielDatei": null, "grundlage": null,
    "vorgeschlagenAm": null, "begruendung": null,
    "seiten": {
      "SHORT": { "minEindeutigkeitProzent": 67, "minErwarteteBewegungProzent": 0,
                 "limit": { "methode": "fest", "bezug": null, "wert": 1, "text": "+1 % über Ausgangskurs" },
                 "stopLoss": { "methode": "fest", "bezug": null, "wert": 35, "text": "+35 % über Einstieg" },
                 "takeProfit": { "methode": "fest", "bezug": null, "wert": 35, "text": "−35 % unter Einstieg" },
                 "ausstieg": "schluss", "faelleBis": "2026-11-27" },
      "LONG": null
    }
  },
  "vorschlaege": [],
  "walkForward": { "suchFaelleBis": "2026-11-27", "pruefFaelleAb": "2026-11-28", "suchFaelle": 76, "pruefFaelle": 38 },
  "ergebnisse": [
    { "seite": "SHORT", "baustein": null, "kandidat": "beste", "methoden": { "...": "wie Seite" },
      "suche": { "trades": 76, "ausgefuehrt": 60, "imGewinn": 38, "gewinnUsd": 9120.0 },
      "pruefung": { "trades": 38, "ausgefuehrt": 24, "imGewinn": 15, "gewinnUsd": 3180.0 },
      "stabilitaet": { "abendeInFolge": 4, "schwankungUsd": 610.0, "text": "seit 4 Abenden vorn, Schwankung ±610 USD" },
      "hinweis": null }
  ]
}
```

---

## 5. `echter-handel.json`

Tagebuch der gespeicherten Morgen-Entscheidungen (`TradeResults.echterHandel`) mit Ergebnis, kumulierter Kurve und der
Vergleichszeile „heutiger Stand rückwirkend“. Keine KI-Aufrufe.

| Feld | Typ | Bedeutung |
|---|---|---|
| `erstellt` | Zeitpunkt | |
| `einsatzUsd` | Zahl | |
| `seit` | Tag \| null | erster Tag mit gespeicherter Entscheidung |
| `summe` | Objekt | `{ "gesamt": Bilanz, "SHORT": Bilanz, "LONG": Bilanz }` über alle Tage |
| `handelsstopp` | Liste | Trades mit unbekanntem Ergebnis: `{ "tag": Tag, "symbol": Text, "seite": Seite, "ausgefuehrt": bool }` |
| `kurve` | Liste | je Handelstag (aufsteigend) die kumulierten Werte, siehe unten |
| `tage` | Liste | Tagebuch, neuester Tag zuerst |
| `rueckwirkend` | Objekt \| null | Vergleichszeile, siehe unten; null, wenn nichts freigegeben ist |

`kurve[]`: `{ "tag": Tag, "gesamtUsd": USD, "shortUsd": USD, "longUsd": USD, "rueckwirkendUsd": USD | null }` –
jeweils Summe aller Tage bis einschließlich `tag`. Ein Tag ohne Trade erscheint trotzdem (Wert unverändert), wenn an
ihm Fälle gespeichert wurden.

`tage[]`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `tag` | Tag | |
| `bausteine` | Liste Text | an diesem Tag freigegebene Bausteine (aus `freigaben-je-tag.json` im Datenordner; für Tage davor die an diesem Tag zutreffenden Bausteine der Entscheidungen) |
| `strategieDatei` | Text \| null | an diesem Tag geltende Fassung, z. B. `handels-strategie-01.properties`; null für Tage vor `freigaben-je-tag.json` |
| `strategie` | Objekt | `{ "SHORT": Text \| null, "LONG": Text \| null }` – Strategie-Text aus `TradeDecision.strategy` |
| `bilanz` | Bilanz | des Tages |
| `entscheidungen` | Liste | alle Fälle des Tages, nach `zeit` aufsteigend |

`entscheidungen[]`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `id` | Text | Fall-Id |
| `symbol` | Text | |
| `zeit` | Zeitpunkt | `TradeDecision.decidedAt`; die Maske zeigt die Uhrzeit New York |
| `seite` | Seite \| null | |
| `gehandelt` | bool | `TradeDecision.trade()` |
| `grund` | Text \| null | warum nicht gehandelt (`TradeDecision.reason`) |
| `bausteine` | Liste Text | zutreffende freigegebene Bausteine |
| `order` | Objekt \| null | `{ "limitProzent": Prozent, "takeProfitProzent": Prozent, "stopLossProzent": Prozent, "text": Text }`; `text` = `describe()` |
| `ergebnis` | Objekt \| null | null ohne Trade; sonst `{ "ausstieg": "NOT_FILLED" \| "TAKE_PROFIT" \| "STOP_LOSS" \| "CLOSE" \| "ZEIT", "einstiegZeit": Zeitpunkt \| null, "einstieg": Zahl \| null, "ausstiegZeit": Zeitpunkt \| null, "ausstiegKurs": Zahl \| null, "gewinnUsd": USD }` (aus `OrderSimulator.Outcome`; `ZEIT` = Ausstieg zu fester Zeit) |
| `handelsstopp` | bool | Ergebnis unbekannt (`haltedUnknown`), zählt in keiner Summe |

`rueckwirkend`: heutige freigegebene Bausteine und geltende Strategie auf allen gespeicherten Fällen mit gespeicherten
Minutenkerzen, nur aus gespeicherten Ergebnissen (zutreffende Bausteine aus den Antworten von Prompt 10, die Schätzung
mit den heute zutreffenden Baustein-Anweisungen: die Morgen-Schätzung, wenn der Morgen genau diese Vorlage nutzte,
sonst aus dem Backtest-Speicher der Baustein-Prüfung). Fehlt die passende Schätzung, zählt die Morgen-Schätzung;
`ersatzFaelle` zählt diese Fälle. Die Order wird wie im Echten Handel auf den gespeicherten Minutenkerzen gespielt.

| Feld | Typ | Bedeutung |
|---|---|---|
| `faelle` | int | alle berücksichtigten Fälle |
| `ersatzFaelle` | int | Fälle mit Morgen-Schätzung als Ersatz |
| `gesamt` | Bilanz | |
| `SHORT` | Bilanz | |
| `LONG` | Bilanz | |
| `bausteine` | Liste Text | heute freigegebene Bausteine |
| `strategieDatei` | Text \| null | heute geltende Fassung |

```json
{
  "erstellt": "2026-12-04T22:41:07+01:00",
  "einsatzUsd": 10000,
  "seit": "2026-11-30",
  "summe": { "gesamt": { "trades": 23, "ausgefuehrt": 17, "imGewinn": 11, "gewinnUsd": 4870.0 },
             "SHORT": { "trades": 19, "ausgefuehrt": 14, "imGewinn": 10, "gewinnUsd": 5340.0 },
             "LONG": { "trades": 4, "ausgefuehrt": 3, "imGewinn": 1, "gewinnUsd": -470.0 } },
  "handelsstopp": [],
  "kurve": [ { "tag": "2026-11-30", "gesamtUsd": 1250.0, "shortUsd": 1250.0, "longUsd": 0.0, "rueckwirkendUsd": 1400.0 } ],
  "tage": [
    { "tag": "2026-12-04", "bausteine": ["Kein Unternehmensbericht", "Prefunded Warrants"],
      "strategieDatei": "handels-strategie-01.properties",
      "strategie": { "SHORT": "short.limitPercent=1 …", "LONG": null },
      "bilanz": { "trades": 2, "ausgefuehrt": 2, "imGewinn": 1, "gewinnUsd": 460.0 },
      "entscheidungen": [
        { "id": "2026-12-04_SGRX", "symbol": "SGRX", "zeit": "2026-12-04T13:42:10Z", "seite": "SHORT", "gehandelt": true,
          "grund": null, "bausteine": ["Kein Unternehmensbericht"],
          "order": { "limitProzent": 12, "takeProfitProzent": 30, "stopLossProzent": 20, "text": "Short, Limit +12 %, TP 30 %, SL 20 %" },
          "ergebnis": { "ausstieg": "TAKE_PROFIT", "einstiegZeit": "2026-12-04T14:31:00Z", "einstieg": 4.12,
                        "ausstiegZeit": "2026-12-04T17:05:00Z", "ausstiegKurs": 2.88, "gewinnUsd": 1420.0 },
          "handelsstopp": false }
      ] }
  ],
  "rueckwirkend": { "faelle": 61, "ersatzFaelle": 7,
                    "gesamt": { "trades": 27, "ausgefuehrt": 21, "imGewinn": 14, "gewinnUsd": 6120.0 },
                    "SHORT": { "trades": 24, "ausgefuehrt": 19, "imGewinn": 13, "gewinnUsd": 6400.0 },
                    "LONG": { "trades": 3, "ausgefuehrt": 2, "imGewinn": 1, "gewinnUsd": -280.0 },
                    "bausteine": ["Kein Unternehmensbericht", "Prefunded Warrants"],
                    "strategieDatei": "handels-strategie-01.properties" }
}
```

---

## 6. `pruefer.json`

Bericht des Prüfers (Prompt 9) nach dem Optimierer-Lauf.

| Feld | Typ | Bedeutung |
|---|---|---|
| `erstellt` | Zeitpunkt | |
| `bericht` | Bericht \| null | neuester Bericht; null, wenn es noch keinen gibt |
| `fruehere` | Liste Bericht | bis zu 10 ältere Berichte, neuester zuerst |

`Bericht`: `{ "tag": Tag, "zeit": Zeitpunkt | null, "lauf": Text | null, "text": Text }`. `text` ist der Bericht im
Klartext; Absätze durch Leerzeile (`\n\n`) getrennt, Aufzählungen als Zeilen mit `- `.

```json
{
  "erstellt": "2026-12-04T22:41:07+01:00",
  "bericht": { "tag": "2026-12-04", "zeit": "2026-12-04T22:30:12+01:00", "lauf": "Baustein-gegen-Schwäche",
               "text": "Der Lauf fand …\n\nAuffällig: …" },
  "fruehere": []
}
```

---

## Was die Maske außerdem direkt liest

- Verzeichnis `config/` und `config/bausteine/` (GitHub-Contents-API), um offene Vorschläge und Hinweise zu erkennen,
  die seit dem Abendlauf erledigt oder hinzugekommen sind. Was nicht mehr existiert, zeigt sie als „erledigt“ ohne
  Knöpfe; ein Vorschlag ohne Eintrag in den JSON-Dateien erscheint mit „noch keine Prüfdaten“.
- Den Text der Vorschlagsdatei und der geltenden Datei, um den Zeilen-Diff zu zeigen.

## Aktionen der Maske (Commits auf `main`)

| Knopf | Änderung im Baum | Commit-Nachricht |
|---|---|---|
| Freigeben (Baustein, Fassung, Strategie) | Vorschlagsdatei löschen, gleicher Inhalt unter dem Namen ohne Präfix (ersetzt bei einem geänderten Baustein die bestehende Datei) | `Freigabe: <Zieldatei>` |
| Ablehnen (Vorschlag) | Vorschlagsdatei löschen | `Abgelehnt: <Vorschlagsdatei>` |
| Entfernen (Baustein mit Hinweis) | Baustein-Datei und Hinweisdatei löschen | `Entfernt: <Name>` |
| Behalten (Baustein mit Hinweis) | Hinweisdatei löschen | `Abgelehnt: <Hinweisdatei>` |

Dateinamen in Nachrichten ohne Ordner (`Freigabe: prompt-3-bewertung-03.txt`, `Freigabe: Kleiner Float.txt`). Die
JSON-Dateien ändert die Maske nicht; der nächste Abendlauf schreibt sie neu.
