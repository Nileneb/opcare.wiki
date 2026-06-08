# Brandschutz-Organisation (§ 10 ArbSchG / ASR A2.2/A2.3 / DIN 14096)

Die **organisatorische** Brandschutz-Ebene: Brandschutzordnung, Begehungs-Eigenkontrolle mit Mängel-Workflow und
Räumungs-/Evakuierungsübung mit Frist-Ampel. Eigene Domäne `Brandschutz`, Route `/brandschutz`.

![Brandschutz](brandschutz.png)

> **Abgrenzung (keine Redundanz):** Die **Technik-Prüfung** (Feuerlöscher, Brandmeldeanlage, RWA) liegt im
> [[Haustechnik|Wartungsplan]] (`AssetKategorie::Brandschutz`), die **Brandschutzhelfer-Ausbildung** in den
> [[Arbeitsschutz Nachweise]] (`NachweisTyp::Brandschutzhelfer`, ASR A2.2). Dieses Modul ergänzt rein die
> betrieblich-organisatorische Ebene.

## Norm

- **§ 10 ArbSchG** — Maßnahmen für **Brandbekämpfung und Evakuierung** treffen + zuständige Beschäftigte benennen.
- **ASR A2.2 / A2.3** — Maßnahmen gegen Brände, Flucht-/Rettungswege, **Räumungsübungen in angemessenen Zeitabständen**.
- **DIN 14096** — Brandschutzordnung Teil A (Aushang) / B (alle Beschäftigten) / C (besondere Aufgaben),
  Überprüfung alle 2 Jahre.
- **DGUV Information 205-001** — betriebliche Eigenkontrolle/Begehung. Heime = Sonderbauten (Landesbauordnung) →
  die Eigenkontroll-Begehung ist die betriebliche Vorstufe zur behördlichen Brandverhütungsschau.

> **Ehrlich:** opcare führt Brandschutzordnung (Dokument + Revisions-Ampel), Begehungs-Protokolle mit
> Mängel-Workflow und Räumungsübungs-Nachweise mit Frist-Ampel. Die behördliche Brandschau, die bauliche
> Ertüchtigung und die Anlagen-Wartung bleiben außerhalb.

## Funktion

- **Brandschutzordnung** je Teil A/B/C mit Version + Freigabe → **Revisions-Ampel** (überfällig rot / ≤ 30 Tage
  gelb / aktuell grün; Entwurf = rot).
- **Begehungen** je Bereich (Eigenkontrolle) mit **Frist-Ampel** + **Mängel** (Schwere gering/wesentlich/kritisch,
  Frist, behoben-Workflow); Badge „N offene Mängel" + höchste offene Schwere. Die jüngste Begehung je Bereich treibt
  die Frist (Max-Semantik — ein nachgetragener älterer Datensatz setzt die Frist nicht zurück).
- **Räumungs-/Evakuierungsübung** (§ 10 ArbSchG): Datum, Szenario, Teilnehmer, Dauer, Erkenntnisse + Frist-Ampel.

## Modell

- `Brandschutzordnung` (Revisions-Ampel, gespiegelt vom Hygieneplan), `Brandschutzbegehung` (Frist-Ampel + SSOT
  `offeneMaengel()`), `Brandschutzmangel` (Schwere/Frist/behoben), `Raeumungsuebung` (Frist-Ampel).
- Service `BrandschutzMonitor` (tenant-scoped Übersicht, jüngste je Bereich, überfällig-Zählung).
