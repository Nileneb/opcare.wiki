# Warenwirtschaft — Normbereiche

Vier Normbereiche auf der FIFO-Spine (Lagerschicht → Schichtabgang), compliance-maximal und **ehrlich**
verankert (aktuelle Fassung, ordentlichste Nachweise).

## Charge / MHD-Rückverfolgung & Lieferanten (Art. 18 VO (EG) 178/2002)

![Rückverfolgung](rueckverfolgung.png)

Jeder Wareneingang erfasst Lieferant, Charge/Los-Nr. und MHD.

- **„Eine Stufe zurück" (Pflicht):** Die Großküche ist Lebensmittelunternehmer — jederzeit muss angegeben werden,
  von welchem Lieferanten eine Ware stammt.
- **„Eine Stufe vor" (kein Pflicht-Element, interner Mehrwert):** Abgabe an Endverbraucher (Bewohner) → keine
  gesetzliche Vorwärts-Pflicht. Wir bauen sie dennoch als **internen Rückruf** (welcher Bewohner/welche Abteilung
  hat die betroffene Charge erhalten).
- `Chargenverfolgung` liefert je Charge: Lieferant (zurück) + Abgangskette mit Bewohner/Abteilung (vor).
  `MhdMonitor` ampelt ablaufende/abgelaufene Bestände. Aufbewahrung (Doku-Hinweis): BVL 5 Jahre, kurz-MHD MHD+6 Mon.

## Pflegehilfsmittel-Verbrauch (§ 40 SGB XI)

![Pflegehilfsmittel](pflegehilfsmittel.png)

Bewohnerbezogener Verbrauch „zum Verbrauch bestimmter Pflegehilfsmittel" (PG 54); je Bewohner je Monat gegen die
42-€-Referenz geampelt.

> **Rechtskontext (ehrlich):** Die 42-€-Pauschale (§ 40 Abs. 2 SGB XI) gilt **nur ambulant/häuslich**.
> Vollstationäre Heimbewohner haben **keinen Anspruch** — der Träger trägt diese Mittel über den Pflegesatz. Die
> Auswertung ist für stationäre Bewohner daher **interne Kostentransparenz**, kein Erstattungsanspruch. Die Seite
> weist diesen Kontext sichtbar aus.

## Gefahrstoffverzeichnis (§ 6 Abs. 12 GefStoffV)

![Gefahrstoffe](gefahrstoffe.png)

Gesetzliches Verzeichnis je Gefahrstoff mit den fünf Pflichtangaben (Bezeichnung, CLP-Einstufung/H-Sätze,
Mengenbereich, Arbeitsbereiche, SDB-Verweis inkl. Versionsdatum). Compliance-maximal zusätzlich: Signalwort,
GHS-Piktogramme, P-Sätze, Lagerort, Betriebsanweisung. Das SDB-PDF wird als Media archiviert und tenant-scoped +
signiert ausgeliefert.

**§ 14 GefStoffV — Betriebsanweisung (ergänzt):** je Gefahrstoff eine **druckbare Betriebsanweisung** (TRGS-555-Layout)
— aus den Verzeichnis-Daten generiert plus die Abschnitte Schutzmaßnahmen / Verhalten bei Störungen / Erste Hilfe /
Entsorgung. Browser-Druck (`@media print`), verlinkt aus dem Verzeichnis (`/gefahrstoffe/{artikel}/betriebsanweisung`).
§ 14 Abs. 2 (jährliche Unterweisung) als Verweis auf die Arbeitsschutz-Nachweise.

## Beschaffung / Bestellwesen

![Beschaffung](beschaffung.png)

Bestellung beim Lieferanten → Wareneingang gegen offene Bestellposition (Teillieferung, Status
Bestellt → Teilweise → Geliefert). Über die offene Menge hinaus wird eine Exception geworfen (kein stilles
Klemmen). Bedarfsvorschlag aus dem Unterbestand.

## Norm-Anker

- **Art. 18 VO (EG) Nr. 178/2002** — Rückverfolgbarkeit (one step back/forward).
- **§ 40 Abs. 2 SGB XI** — Verbrauchspflegehilfsmittel, 42 €/Monat (nur ambulant), PG 54.
- **§ 6 Abs. 12 GefStoffV** (Fassung 17.12.2025) — Gefahrstoffverzeichnis; **§ 14** Betriebsanweisung;
  **Art. 31 REACH** SDB; **CLP-VO (EG) 1272/2008** GHS.
