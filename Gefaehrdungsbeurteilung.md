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
