# HACCP-Eigenkontrolle Küche — Temperatur-CCP-Überwachung

Macht die HACCP-Pflicht-Eigenkontrolle der Heimküche an ihrem kritischsten Punkt operativ: die
**Temperaturüberwachung** der kritischen Kontrollpunkte (CCPs). Teil der Catering-Domäne, Route `/haccp`.

![HACCP](haccp.png)

## Norm

- **VO (EG) 852/2004 Art. 5:** HACCP-basiertes Eigenkontrollverfahren (CCP, Grenzwerte, Überwachung,
  Korrekturmaßnahmen, Dokumentation).
- **LMHV §§ 3/4:** betriebseigene Maßnahmen + Schulung.
- **Grenzwerte (DIN 10508):** Kühlung ≤ **7 °C**, Tiefkühlung ≤ **−18 °C**, Heißhaltung/Warmausgabe ≥ **65 °C**.

> **Umfang:** Das Tagesblatt überwacht die CCP-Grenzwerte (HACCP-Prinzip 4/5). Die vorgelagerte
> **Gefahrenanalyse (Prinzip 1–3)** ist als eigenes Register gebaut (siehe unten); die physische Umsetzung
> (Reinigung, Schulung) bleibt naturgemäß Aufgabe der Küchenleitung.

## Funktion

- **Messpunkte** je CCP (z. B. „Kühlhaus", „Tiefkühltruhe", „Bain-Marie Ausgabe") mit Art → Default-Grenzwert.
- **Tagesblatt:** je Messpunkt heutige Messung erfassen (°C, Zeitpunkt — nicht in der Zukunft) → `abweichung`
  automatisch gegen den Grenzwert (Kühlen: Ist > Soll = Abweichung; Heißhalten: Ist < Soll = Abweichung;
  Grenzwert exakt = OK).
- **Bei Abweichung:** roter Pflicht-Kasten (Soll/Ist) bleibt offen, bis eine **Korrekturmaßnahme** dokumentiert
  ist — tag-übergreifend (`offeneAbweichungen()` als single source of truth: jede offene Abweichung bleibt
  sichtbar, egal von welchem Tag).

## Gefahrenanalyse-Register (HACCP-Prinzip 1–3)

Route `/haccp/gefahrenanalyse`. Beantwortet die der Temperaturüberwachung **vorgelagerte** Frage: *warum* ist ein
Punkt ein CCP, welche Gefahr wird dort beherrscht, und gibt es signifikante Gefahren ohne Lenkung?

![Gefahrenanalyse-Register](gefahrenanalyse.png)

- **Je Prozessschritt** (z. B. „Wareneingang Kühlware", „Speisenausgabe") werden **Gefahren** erfasst:
  Gefahrenart **B/C/P/A** (biologisch/chemisch/physikalisch/allergen) + **Risiko = Wahrscheinlichkeit × Schwere**
  (3×3, gering/mittel/hoch).
- **CCP-Entscheidung** je Gefahr: als CCP markierte Gefahren werden **mit dem zugehörigen Überwachungs-Messpunkt
  des Tagesblatts verknüpft** — das Register begründet, was das Tagesblatt misst.
- **Lenkungsmaßnahmen** je Gefahr (CCP-Lenkung / operative Prozesslenkung / Basishygiene-PRP) mit Frist,
  Umsetzung und **Verifizierung** (Prinzip 6); Verifizierungs-Frist-Ampel je Analyse.
- **Lücken werden rot ausgewiesen, nicht verschwiegen:** signifikante Gefahr ohne Lenkungsmaßnahme sowie „als CCP
  eingestuft, aber kein Überwachungs-Messpunkt verknüpft" (Prinzip 4 nicht erfüllt).

Norm: VO (EG) 852/2004 Art. 5, **Codex Alimentarius CAC/RCP 1-1969** (7 HACCP-Grundsätze), LMIV (Allergene).

## Naheliegender Fast-Follow

**Reinigungs-/Desinfektionsplan** (Aufgaben mit Intervall + Erledigungs-Nachweis, Frist-Ampel) als weitere
HACCP-Eigenkontroll-Säule neben Temperatur und Gefahrenanalyse — und ein geführter CCP-Entscheidungsbaum.
