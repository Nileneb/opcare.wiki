# HACCP-Eigenkontrolle Küche — Temperatur-CCP-Überwachung

Macht die HACCP-Pflicht-Eigenkontrolle der Heimküche an ihrem kritischsten Punkt operativ: die
**Temperaturüberwachung** der kritischen Kontrollpunkte (CCPs). Teil der Catering-Domäne, Route `/haccp`.

![HACCP](haccp.png)

## Norm

- **VO (EG) 852/2004 Art. 5:** HACCP-basiertes Eigenkontrollverfahren (CCP, Grenzwerte, Überwachung,
  Korrekturmaßnahmen, Dokumentation).
- **LMHV §§ 3/4:** betriebseigene Maßnahmen + Schulung.
- **Grenzwerte (DIN 10508):** Kühlung ≤ **7 °C**, Tiefkühlung ≤ **−18 °C**, Heißhaltung/Warmausgabe ≥ **65 °C**.

> **Ehrlich:** opcare = laufendes **Eigenkontroll-Journal für den CCP „Temperatur"**. Das vollständige
> HACCP-Konzept (Gefahrenanalyse, Schulung) bleibt Aufgabe der Küchenleitung.

## Funktion

- **Messpunkte** je CCP (z. B. „Kühlhaus", „Tiefkühltruhe", „Bain-Marie Ausgabe") mit Art → Default-Grenzwert.
- **Tagesblatt:** je Messpunkt heutige Messung erfassen (°C, Zeitpunkt — nicht in der Zukunft) → `abweichung`
  automatisch gegen den Grenzwert (Kühlen: Ist > Soll = Abweichung; Heißhalten: Ist < Soll = Abweichung;
  Grenzwert exakt = OK).
- **Bei Abweichung:** roter Pflicht-Kasten (Soll/Ist) bleibt offen, bis eine **Korrekturmaßnahme** dokumentiert
  ist — tag-übergreifend (`offeneAbweichungen()` als single source of truth: jede offene Abweichung bleibt
  sichtbar, egal von welchem Tag).

## Naheliegender Fast-Follow

**Reinigungs-/Desinfektionsplan** (Aufgaben mit Intervall + Erledigungs-Nachweis, Frist-Ampel) als zweite
HACCP-Eigenkontroll-Säule neben der Temperatur.
