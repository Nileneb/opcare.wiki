# Tauschbörse, Krankmeldung & Mindest-Fachkraftquote

Selbstverwaltung der Dienste durch die Mitarbeitenden plus eine harte Fachkraft-Bedingung im Auto-Generator.

![Tauschbörse & Krankmeldung](tauschboerse.png)

## Krankmeldung / Abwesenheit

Mitarbeitende melden sich krank (oder Urlaub/Sonstiges) über einen Zeitraum. Eine Krankmeldung **öffnet die
betroffenen Dienste automatisch als Vertretungs-Anfrage** und macht die Person für den Auto-Dienstplan an diesen
Tagen nicht planbar. Die PDL (Planungsrecht) kann auch für andere melden.

## Dienste tauschen / Vertretung übernehmen

- **Meine Dienste** → „Abgeben / Tauschen" stellt einen Dienst in die Börse.
- **Offene Vertretungen & Tausche** → „Übernehmen". Der Dienst geht dann auf die übernehmende Person über —
  nach harter Prüfung (kein Doppeldienst am selben Tag, § 3 ArbZG Wochenhöchstarbeitszeit ≤ 48 h). Sonst Ablehnung.
- Eigene Anfragen lassen sich zurückziehen.

### Qualifikations-Matching
Eine **Fachkraft-Vertretung erfordert eine Fachkraft** — gibt eine Fachkraft ihren Dienst ab, kann ihn nur eine
andere Fachkraft übernehmen; eine Hilfskraft sieht „nicht übernehmbar". So bleibt die Fachkraftquote gewahrt.

### Push-Benachrichtigung
Eine Krankmeldung mit offenen Diensten benachrichtigt die Leitung sofort — In-App-Glocke im Header (database) plus
Push via Reverb (broadcast). Die Glocke verlinkt direkt in die Tauschbörse.

![Benachrichtigungs-Glocke](benachrichtigung-glocke.png)

## Mindest-Fachkraftquote (Auto-Generator)

Der [[Auto Dienstplan]]-Generator erzwingt je Schicht eine Mindest-Fachkraftzahl
(`floor(Soll-Besetzung × Fachkraftquote)`, Nachtdienst immer ≥ 1 Fachkraft). Fehlt eine erforderliche Fachkraft,
bleibt der Pflichtplatz offen und wird transparent als „Fachkraft nötig" gemeldet. Die Quote ist je Einrichtung einstellbar.

## Architektur

Domäne `App\Domains\Scheduling`: `Abwesenheit`, `ShiftSwapRequest`, `ShiftCoverageService`, Livewire `Tauschboerse`
(`/tauschboerse`). Generator-Erweiterung um Fachkraftquote + Abwesenheits-Sperre.
