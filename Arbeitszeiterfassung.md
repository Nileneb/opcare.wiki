# Arbeitszeiterfassung (BAG/EuGH)

Seit dem BAG-Beschluss (1 ABR 22/21, im Anschluss an EuGH C-55/18) besteht die **Pflicht zur Erfassung der
Arbeitszeit**. opcare bildet das direkt am Dienstplan ab — Ist neben dem Soll.

![Zeiterfassung](zeiterfassung.png)

## Funktion

- **Stempeln** — „Kommen" startet eine laufende Buchung, „Gehen" schließt sie (mit Pause). Manuelle Erfassung
  und Korrektur eigener Buchungen ist möglich.
- **Meine Woche** — alle eigenen Buchungen mit Ist-Stunden (Pause + Nachtschicht über Mitternacht korrekt);
  Ist gegen das **geplante Dienstplan-Soll** der Woche.
- **Team-Übersicht (Leitung)** — Ist vs. Soll je Mitarbeiter:in inkl. Differenz; verbindet die Ist-Erfassung
  mit dem [[Dienstplan Arbeitsrecht|Dienstplan]] (das Soll kommt aus den geplanten Schichten).

## Architektur

Domäne `App\Domains\Scheduling`: `Zeitbuchung` (user/datum/beginn/ende/pause) mit Ist-Stunden-Logik;
das Soll kommt aus `ShiftAssignment` + der gemeinsamen Stunden-Berechnung des `WorkingHoursAnalyzer`.
Tenant-scoped, jede:r erfasst die eigene Zeit, die Leitung sieht alle. Vision-Stufe 4
([[Ein Altenheim eine App]]).
