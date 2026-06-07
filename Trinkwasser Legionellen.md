# Trinkwasser / Legionellen-Überwachung (TrinkwV 2023)

Macht die gesetzliche Legionellen-Untersuchungspflicht für Trinkwasser-Großanlagen im Heim operativ
(Facility/Haustechnik). Route `/trinkwasser`.

![Trinkwasser](trinkwasser.png)

## Norm (aktuellste Fassung: TrinkwV 2023, in Kraft 24.06.2023)

- **§ 31** Untersuchungspflicht: **Großanlagen** zur Trinkwassererwärmung (> 400 l Speicher ODER > 3 l Leitung)
  **mit Vernebelung** (Duschen) → Legionellen-Untersuchung. Heim (öffentlich/gewerblich) = **jährlich**.
- **Anlage 3 Teil II:** technischer Maßnahmenwert **100 KbE / 100 ml**.
- **§ 51:** bei Überschreitung Ursachenuntersuchung + Maßnahmen + **Anzeige an das Gesundheitsamt**.

> **Ehrlich:** opcare bildet die Doku-/Fristenpflicht ab (wer, wann, wo, welcher Wert, nächste Frist,
> Überschreitungs-Workflow). Die akkreditierte Probennahme/Analytik macht ein zugelassenes Labor.

## Funktion

- **Anlagen + Probenahmestellen** je Gebäude/Strang (repräsentativ: Austritt Erwärmer + entferntester Punkt).
- **Frist-Ampel** wie der Wartungsplan: jährliche Untersuchung überfällig = rot, < 30 Tage = gelb, sonst grün.
- **Befund erfassen** (Datum, Stelle, KbE-Wert, Labor) → `ueberschreitung` automatisch (`≥ 100`),
  `letzte_untersuchung_am` als Max fortgeschrieben (ein Zukunftsdatum ist gesperrt — sonst würde die Frist
  fälschlich grün; ein nachgetragener älterer Befund setzt die Frist nicht zurück).
- **§ 51-Pflicht-Kasten** (rot): bei Überschreitung offen, bis **Maßnahme UND Gesundheitsamt-Meldung** gesetzt sind
  — die Pflicht wird sichtbar gemacht, nicht weggeklickt (`offenerBefund()` als single source of truth).
