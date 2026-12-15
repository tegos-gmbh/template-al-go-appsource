# tegos – Produkt-Repo (AppSource)

> Wird über `tegos-gmbh/template-al-go-appsource` verteilt. Nicht hier ändern, sondern im Template.
> Repo-spezifisches (Architektur, Add-ins, Testdaten/bc-ui-harness) gehört in die `CLAUDE.md` im Repo-Root.

Eines unserer Business-Central-Produkte, meist auf AppSource veröffentlicht und von Kunden-Apps und anderen Produkten verwendet. **Jede Änderung kann fremden Code brechen.** Antworten auf Deutsch; Code, Captions und Kommentare im Code auf Englisch.

## Aufbau

- Ein Repo mit AL-Go (`.AL-Go/`, `.github/`), darin eine Core-App und ggf. Adapter-Apps – eine App ist ein Ordner mit `app.json`.
- **Adapter-Apps** (`*-enwis`, `*-ecm`, `*-opplus`, `*-connect` …) enthalten nur die Integration zum jeweiligen Fremdprodukt; Kernlogik gehört in die Core-App.
- Arbeite in der App, zu der die Aufgabe gehört; lies vorher dort `app.json` (`dependencies`, `application`, `runtime`, `idRanges`, `version`) und `AppSourceCop.json` (`mandatoryPrefix`, `supportedCountries`).
- `.alpackages` und `.snapshots` nie ändern.

## Referenzcode

- Abhängigkeiten (tegossuite, andere Produkte, Microsoft): vor Verwendung im Quellcode nachsehen, nicht raten, Signaturen exakt übernehmen. Wo der Quellcode lokal liegt, steht in der persönlichen Claude-Konfiguration; sonst in den Symbolen unter `.alpackages`.
- Integration nur über veröffentlichte Events/Interfaces anderer Apps, nicht über deren interne Objekte.
- Referenzcode nie ändern.

## Konventionen

- **Präfix** aus `AppSourceCop.json` – für neue Objekte sowie Felder und Aktionen in Extensions.
- **Dateinamen:** `<Prefix><ObjectNameShort>.<ObjectTypeShortPascalCase>.al`.
- **Objekt-IDs** über das ID-Ninja-MCP vergeben, nur aus den `idRanges` der App, nie selbst ausdenken.
- **Captions** im Code englisch; jede neue Caption/jedes Label braucht DE- und EN-Übersetzung in den XLF-Dateien unter `Translations/`, bevor die Aufgabe fertig ist. Die `.g.xlf` nie von Hand bearbeiten.
- **Modernes AL:** `SetLoadFields` bei Teil-Lesezugriffen, `IsEmpty()` statt `Count()`, `actionref` in `area(Promoted)` statt `Promoted*`-Properties, kein `with`, kein `CaptionML`, Labels statt Text-Konstanten.
- **Kein `Commit()`** ohne zwingenden Grund. Schreibzugriffe in `[TryFunction]` sind erlaubt (Cloud-Standard, bei OnPrem-Kunden im Dienst aktiviert).
- **Code-Analyse:** `CodeCop` + `AppSourceCop`, Ruleset `.vscode/ruleset.json` – Warnungen beheben, nicht unterdrücken.
- Kleinste sinnvolle Änderung, bestehende Architektur respektieren, keine Nebenbei-Refactorings.

## Kompatibilität (AppSource)

- **Keine Breaking Changes** an Öffentlichem: Tabellen, Felder, öffentliche Prozeduren, Events, Interfaces, erweiterbare Enums, API-Seiten. Stattdessen:
  - `ObsoleteState = Pending` mit `ObsoleteReason` und `ObsoleteTag` (nächste Hauptversion aus `app.json`), erst in einer späteren Version `Removed`.
  - Code dafür in `#if not CLEANxx … #endif` einschließen, wenn das Repo das so macht.
- Interne Logik `Access = Internal` bzw. `internal procedure`; nur bewusst Öffentliches public machen.
- Neue Erweiterungspunkte als `IntegrationEvent(false, false)` mit IsHandled-Muster; veröffentlichte Event-Signaturen nie ändern.
- **Upgrade:** Datenänderungen nur über Upgrade-Codeunit mit Upgrade-Tag, idempotent.
- **Permission Sets:** neue Tabellen, Seiten und Codeunits in die bestehenden Permission Sets der App aufnehmen.

## Grenzen

- Nie publishen, deployen, `ForceSync` ausführen oder in eine Kunden-/Produktivumgebung schreiben. Das Business-Central-MCP nur lesend nutzen, außer es wird ausdrücklich anders verlangt.
- Nie committen oder pushen ohne Aufforderung.
- Keine Kundendaten oder Zugangsdaten in Dateien, Commits oder Tickets schreiben.
