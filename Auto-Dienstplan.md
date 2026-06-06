# Auto-Dienstplan-Generator

Die Krönung der Dienstplanung: Aus Soll-Dienstplan, Negativ-Regeln (ArbZG), Positiv-Regeln (Ergonomie) und
Wunschdienstplan erstellt der Generator automatisch einen **Vorschlag** — die PDL muss ihn nur prüfen und freigeben.

![Auto-Dienstplan](auto-dienstplan.png)

## Bedienung

Im Dienstplan: **✨ Automatisch erstellen** füllt die offenen Slots der Woche als Vorschlag (✨, gestrichelt markiert);
bestehende manuelle Zuweisungen bleiben. Dann **Vorschläge freigeben** oder **Verwerfen**.

## Wie es plant

1. **Bedarf**: je Tag × Schicht × Soll-Besetzung ein Slot; schwer zu besetzende zuerst (Nacht, Wochenende).
2. **Harte Grenzen** (ArbZG): Ruhezeit ≥ 11 h, Wochenhöchstarbeitszeit ≤ 48 h, eine Schicht je Tag/Person,
   „Frei/Nicht verfügbar"-Wünsche werden respektiert.
3. **Scoring**: Arbeiten-Wunsch (+), Rest-Pensum bis zum Vertrag (Fairness), Fachkraft-Abdeckung je Schicht,
   Ergonomie-Strafen (Rückwärtsrotation, Quick-Return, zu viele Folge-Tage/-Nächte), Wochenend-Gerechtigkeit.
   Deterministisch (reproduzierbar, kein Zufall).
4. **Unterdeckung** wird transparent gemeldet — nichts wird stillschweigend übergangen.

Generator und Live-Prüfung nutzen dieselben editierbaren Regeln — nach dem Lauf zeigen der ArbZG-Befund, die
Ergonomie-Hinweise und die §-113c-Betreuungsschlüssel-Ampel sofort die Qualität des Vorschlags.

## Architektur

`App\Domains\Scheduling\Support\DienstplanGenerator` (+ `GenerationResult`), neue Felder `shifts.soll_besetzung` und
`shift_assignments.auto_generiert`, eingebunden in den Dienstplan. Verbindet [[Betreuungsschluessel Schichtregeln]]
(Soll + Ergonomie), die ArbZG-Engine ([[Dienstplan Arbeitsrecht]]) und den Wunschdienstplan.
