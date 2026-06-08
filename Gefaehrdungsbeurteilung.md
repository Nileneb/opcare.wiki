# Gefährdungsbeurteilung (§ 5 / § 6 ArbSchG)

Das gesetzliche Fundament des betrieblichen Arbeitsschutzes: die Beurteilung der Arbeitsbedingungen, aus der
sich ergibt, *welche* Schutzmaßnahmen erforderlich sind. Eigene Domäne `Arbeitsschutz`, Route
`/arbeitsschutz/gefaehrdungsbeurteilung`.

![Gefährdungsbeurteilung](gefaehrdungsbeurteilung.png)

> **Abgrenzung:** Die GBU *begründet* die Maßnahmen. Ihre personenbezogene Umsetzung (Unterweisung, Vorsorge,
> Erste Hilfe, BEM, ASiG/DGUV-V2-Betreuung) belegt der separate Screen [[Arbeitsschutz Nachweise]].

## Norm

- **§ 5 ArbSchG** „Beurteilung der Arbeitsbedingungen" — Pflicht jedes Arbeitgebers; **6 Gefährdungsfaktoren**
  (Abs. 3): Arbeitsstätte, physikalische/chemische/biologische Einwirkungen, Arbeitsmittel, Arbeitsverfahren/
  -abläufe/-zeit, unzureichende Qualifikation/Unterweisung, **psychische Belastungen**.
- **§ 6 ArbSchG** „Dokumentation" — Ergebnis der GBU, festgelegte Maßnahmen und Ergebnis ihrer Überprüfung
  dokumentieren.
- **§ 3 Abs. 1 ArbSchG** — Maßnahmen auf Wirksamkeit prüfen und erforderlichenfalls anpassen (Fortschreibung).
- **§ 4 ArbSchG** — Maßnahmen-Rangfolge **TOP**: Technisch vor Organisatorisch vor Personenbezogen.

> **Ehrlich:** opcare führt GBU-Register, Gefährdungen mit Risiko-Einstufung, TOP-Maßnahmen, Fälligkeits-Ampel
> zur Fortschreibung und Wirksamkeitskontrolle — die Dokumentationsgrundlage nach § 6. Die fachliche Beurteilung
> (welche Gefährdung, welches Risiko, welche Maßnahme) bleibt Aufgabe der verantwortlichen Person / Fachkraft
> für Arbeitssicherheit.

## Funktion

- **GBU je Arbeitsbereich/Tätigkeit** (z. B. „Pflege Wohnbereich 1", „Küche", „Haustechnik") — Status
  Entwurf → Freigegeben; erst die Freigabe startet die Fortschreibungs-Uhr.
- **Gefährdungen** je Faktor (§ 5 Abs. 3, mit Paragraphen-Anzeige) + **Risiko-Matrix** (Nohl-light 3×3):
  Wahrscheinlichkeit × Schwere → Risikostufe gering/mittel/hoch.
- **Maßnahmen** nach **TOP-Hierarchie** mit Verantwortlichem und Frist; als umgesetzt markieren +
  **Wirksamkeit prüfen** (§ 3).
- **Frist-Ampel** für die Fortschreibung (überfällig rot, ≤ 30 Tage gelb, grün) + Badge „N offene Maßnahme(n)"
  über alle Gefährdungen einer GBU.
- **Fortschreiben**-Button dokumentiert die erneute Überprüfung (setzt die Frist zurück; Datum als Max — ein
  nachgetragenes älteres Datum setzt die Frist nicht zurück).

## Modell

- `Gefaehrdungsbeurteilung` (Frist-Ampel + SSOT `offeneMassnahmen()`), `Gefaehrdung` (Risiko-Matrix),
  `Schutzmassnahme` (TOP-Typ, umgesetzt/wirksam-geprüft).
- Services: `GbuFortschreiben` (Max-Semantik), `GbuMonitor` (tenant-scoped Übersicht).

## Belastungs-Live-Index (§ 5 Abs. 3 Nr. 6 ArbSchG, live)

Macht den Faktor **psychische Belastung datengetrieben**: ein `BelastungsAnalyzer` berechnet **je Wohnbereich**
einen Index aus Pflegelast (`RiskItem`) + mandantenweiter Personaldeckung (§ 113c) + Spitzenzeit + Ergonomie →
Belastungsstufe `gering/erhöht/hoch/kritisch`.

- **Bewusst schicht-/bereichsbezogen, KEIN Personen-Scoring** — keine § 87-BetrVG-Leistungskontrolle. Personen
  erscheinen nur als „Besetzung der betroffenen Schicht".
- **Belastungs-Panel im Dienstplan** (Ampel je Wohnbereich, eine Quelle für Anzeige + Aktion).
- Überschreitung → **„Leitung melden"** (`Belastungsmeldung` + Benachrichtigung, Dedupe je Station) und
  **„Entlasten"** legt an der psychische-Belastung-Gefährdung der GBU eine `Schutzmassnahme` an (Signal →
  dokumentierte Maßnahme).
- **Offene Belastungsmeldungen + Quittieren** auf diesem GBU-Screen (Sektion oben).
- Mode C (individuelle Auto-Meldung je MA) bewusst NICHT gebaut — § 87 BetrVG/DSFA-pflichtig.

### Lage-Farbverlauf + Beschluss-Freischaltung (Mode B/C)

- **Anzeige** der Belastung als weicher **0-10-Lage-Farbverlauf** (10=grün=gut, rein farblich, keine Zahl) statt
  starrer Stufen — Meldepflicht bleibt intern am Score.
- **Individuelle freiwillige Selbst-Ampel** (0-10-Slider, Energiebarometer-Muster, **kein fremder Einblick**) +
  **selbst-initiierte Überlastungs-Meldung** an die Leitung — beide erst nach einem **Mitarbeitenden-Beschluss**
  (§ 87 BetrVG, Voting-Modul) freigeschaltet. Verwaltung auf der Arbeitsrecht-Seite, offene Selbstmeldungen +
  Quittieren auf diesem GBU-Screen.

![Selbst-Belastungsampel](energiebarometer-belastung.png)
