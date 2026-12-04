# TradingWebUI – Freigabemaske premarket-short

Eine statische Seite (`index.html`, ohne Build-Schritt), über die Vorschläge des ShortLearners freigegeben, abgelehnt
oder Bausteine entfernt werden. Sie zeigt außerdem den Echten Handel, den Status des Abendlaufs, die Handels-Strategie
und den Prüfer-Bericht.

- Die Seite enthält **keine Daten und keine Schlüssel**. Sie liest alles mit dem Token des Nutzers über die
  GitHub-Schnittstelle aus dem privaten Repo `MirkoLuecke/OptionScanner` (Branch `main`):
  - die JSON-Dateien in `premarket-short-data/maske/` (Format: [`docs-format.md`](docs-format.md)), die der Learner
    jeden Abend schreibt,
  - die Konfigurationsdateien in `premarket-short-learner/src/main/resources/config/` (Bausteine, Prompt-Fassungen,
    Handels-Strategie), um Vorschläge mit der geltenden Fassung als Zeilen-Diff zu vergleichen.
- Jede Aktion ist genau ein Commit auf `main` (Git-Data-API) nach einer Bestätigung:

  | Knopf | Wirkung | Commit-Nachricht |
  |---|---|---|
  | Freigeben | Präfix `_yy-MM-dd_` entfernen (bei einem geänderten Baustein ersetzt die Datei die bisherige) | `Freigabe: <Datei>` |
  | Ablehnen | Vorschlagsdatei löschen | `Abgelehnt: <Datei>` |
  | Entfernen | Baustein und Entfernen-Hinweis löschen | `Entfernt: <Name>` |
  | Behalten | nur den Entfernen-Hinweis löschen | `Abgelehnt: <Hinweisdatei>` |

  Ändert sich `main` während der Aktion (der Learner pusht gerade), liest die Seite neu und versucht es einmal erneut.
  Der Learner übernimmt den Commit beim nächsten Pull; die JSON-Dateien zeigen ihn ab dem nächsten Abendlauf. Bis dahin
  markiert die Seite erledigte Vorschläge als „erledigt seit Abendlauf“.

## Einrichtung GitHub Pages

1. Dateien committen und pushen (Branch `main`).
2. Im Repo `TradingWebUI`: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch
   **main**, Ordner **/ (root)**, speichern.
3. Nach ein bis zwei Minuten ist die Seite unter <https://mirkoluecke.github.io/TradingWebUI/> erreichbar.

## Token anlegen (einmal je Browser)

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
   (direkt: <https://github.com/settings/personal-access-tokens/new>).
2. Name z. B. „Freigabemaske“, Ablaufdatum nach Wunsch.
3. **Repository access: Only select repositories → `OptionScanner`**.
4. **Permissions → Repository permissions → Contents: Read and write** (Metadata: Read-only kommt automatisch dazu).
   Keine weiteren Rechte.
5. Token erzeugen, kopieren und beim ersten Öffnen der Seite eingeben.

Meldet die Seite 401, ist der Token ungültig oder abgelaufen; bei 404 fehlt der Zugriff auf `OptionScanner` (Repository
access oder Contents-Recht prüfen). Die Seite fragt dann erneut nach dem Token.

## Sicherheit

- Der Token liegt nur im `localStorage` dieses Browsers für `mirkoluecke.github.io` und geht nur an
  `api.github.com`. Der Knopf **Token entfernen** löscht ihn.
- Wer Zugriff auf diesen Browser hat, kann mit dem Token Dateien in `OptionScanner` ändern. Den Token deshalb nur
  auf eigenen Geräten speichern, kurz befristen und bei Verlust auf GitHub widerrufen.
- Die Seite lädt außer den Schriften von Google Fonts keine fremden Skripte.

## Demo und lokaler Test

`index.html?demo=1` liest Beispieldaten aus `demo/` statt aus der API (keine Anmeldung, keine Commits; die Knöpfe
zeigen nur, welcher Commit entstehen würde). `index.html?demo=leer` zeigt den ersten Tag ohne Datendateien
(„noch keine Daten“).

- `demo/repo/` bildet die Pfade im Repo `OptionScanner` nach (Beispieltexte, keine echten Prompts).
- `demo/listing.json` ersetzt die Verzeichnis-Abfrage; nach Änderungen an `demo/repo/` neu erzeugen.

Lokal braucht die Seite einen Webserver (wegen `fetch`), z. B. `npx --yes http-server -p 8765` im Ordner und dann
<http://127.0.0.1:8765/?demo=1>.
