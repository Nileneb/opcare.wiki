# Haustechnik & Instandhaltung (DIN 31051)

Erste umgesetzte Stufe der [[Ein Altenheim eine App|Vision]] über die Pflege hinaus: ein eigenes
Haustechnik-Modul nach **DIN 31051** (Instandhaltung). Es bringt zugleich das wiederverwendbare
**Meldung/Ticket-Muster** für spätere Module.

![Haustechnik](haustechnik.png)

## Funktion

- **Mangel melden** — jede:r Mitarbeitende meldet einen Defekt (Titel, Ort, Priorität, optional ein
  Betriebsmittel, Beschreibung). Kein Sonderzugang nötig.
- **Meldungs-Queue** — die Haustechnik/Leitung arbeitet sie ab: **offen → in Arbeit → erledigt** (mit Notiz,
  Erledigt-Datum). Priorität farblich (dringend rot).
- **Wartungsplan (Prüffristen)** — Betriebsmittel mit Prüfintervall; aus letzter Prüfung + Intervall ergibt
  sich die nächste Fälligkeit. **Überfällige Prüfungen rot**, fällige bald amber. „geprüft heute" dokumentiert
  die Prüfung. Kategorien decken die einschlägigen Prüfnormen ab: **DGUV V3** (Elektro), **MPBetreibV**
  (Medizinprodukte/Pflegebetten), **BetrSichV** (Aufzug), **TrinkwV** (Legionellen), Brandschutz.

## Top-Störquellen & Notfallvorsorge

![Top-Störquellen & Notfallvorsorge](stoerquellen.png)

Aus denselben Meldungen entsteht eine **datengetriebene Auswertung der häufigsten Ausfälle** der letzten
**6 bzw. 12 Monate** (`/haustechnik/stoerquellen`): je Störquelle Anzahl, davon offen/dringend, letzte Meldung
und Vorsorge-Status. Für die Top-Störquellen wird je eine **Notfallvorsorge** geführt:

- **Mindest-Ersatzteile** (Vorhalten),
- **Dienstleister + schriftlich fixierte Reaktionszeit** (SLA, z. B. „4 h", „nächster Werktag", „24/7-Notdienst"),
- **interne Sofortmaßnahmen** als Checkliste (erste Schritte vor Eintreffen des Dienstleisters).

Die Vorsorge gilt wahlweise für ein konkretes Betriebsmittel oder **kategorieweit**. Häufige Störquellen **ohne**
hinterlegte Vorsorge werden oben **rot als Lücke** ausgewiesen — konkreter Handlungsdruck statt Schönfärben.
Meldungen ohne Anlagenbezug werden als „nicht zugeordnet" geführt (nicht verschluckt); die Liste nennt die
Gesamtzahl der Störquellen, kappt also nicht still auf die Top 10.

## Rollenbasiert

Melden darf jede:r; die Queue und der Wartungsplan sind der Haustechnik/Leitung vorbehalten (neue Rolle
`haustechnik`). Das macht den QM-Checklisten-Punkt **DIN 31051 (`ht_instand`) operativ**.

## Architektur

Domäne `App\Domains\Facility`: `FacilityAsset` (Prüffristen-Logik überfällig/fällig) + `FacilityMeldung`
(Status-Workflow). Tenant-scoped, getestet. Das Ticket-Muster wird von künftigen Meldungsarten
wiederverwendet (siehe Vision-Fahrplan, Stufe 2 ✅).
