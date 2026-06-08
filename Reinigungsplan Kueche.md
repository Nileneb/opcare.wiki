# Reinigungs- und Desinfektionsplan Küche

Zweite HACCP-Eigenkontroll-Säule neben der [[HACCP Kueche|Temperatur-CCP-Überwachung]]. Teil der
Catering-Domäne, Route `/reinigungsplan`.

![Reinigungsplan](reinigungsplan.png)

## Norm

- **VO (EG) 852/2004 Anhang II** (Kap. I/II/V): Betriebsstätten/Ausrüstung **sauber und instand halten**;
  Reinigung/Desinfektion in angemessenen Abständen.
- **LMHV §§ 3/4:** dokumentierter Reinigungsplan „Was — Womit — Wie — Wann — Wer".

> **Ehrlich:** opcare führt **Plan + Erledigungs-Nachweis + Fälligkeits-Ampel**. Die fachgerechte
> Reinigung/Desinfektion selbst (Mittel, Dosierung, Einwirkzeit) bleibt die betriebliche Durchführung.

## Funktion

- **Aufgaben** je Bereich mit Intervall (täglich/wöchentlich/zweiwöchentlich/monatlich/vierteljährlich) +
  Verantwortlichem.
- **Fälligkeits-Ampel** (gespiegelt vom Trinkwasser-/Wartungsplan): überfällig rot „seit X Tagen", bald fällig
  gelb, erledigt grün.
- **„Erledigt" melden** (Datum default heute — nicht in der Zukunft; optional Bemerkung) → append-only Nachweis;
  `letzte_erledigung_am` als Max (ein nachgetragener älterer Nachweis setzt die Frist nicht zurück).
