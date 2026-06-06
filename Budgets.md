# Budget-Setzungen (generisch)

Ein **Budget** ist ein monatliches Limit mit Warn-Schwelle und optionaler harter Sperre. opcare nutzt **ein**
Muster für alle Budget-Töpfe — „Budgets braucht man öfter mal irgendwo".

![Budgets in der Buchhaltung](buchhaltung.png)

## Ein Muster, mehrere Töpfe

Das Auswertungs-Verhalten (Rest, Auslastung %, Ampel, Überschreitung, harte Sperre) liegt im Wertobjekt
`BudgetStatus`, entkoppelt vom konkreten Topf über das Contract `BudgetGrenze`. Damit teilen sich zwei
Anwendungen exakt dasselbe Verhalten:

- **Taschengeldkasse** — `Treuhandbudget` je Treuhandkonto + Barbetrags-Kategorie (§ 27b SGB XII), siehe
  [[Taschengeldkasse]].
- **Hauptbuch** — `Budget` je Sachkonto (typischerweise Abteilungs-Aufwandskonten), siehe
  [[Buchhaltung Warenwirtschaft]].

Ein weiterer Topf (z. B. Projekt-/Sachkostenbudget) implementiert künftig nur das Contract + einen Monitor.

## Verzahnung mit der Buchhaltung

Konto-Budgets werden direkt in der Buchhaltung gepflegt (Limit/Warn-%/Sperre je Konto) und mit Ist-Verbrauch +
Ampel des laufenden Monats angezeigt. Der Budget-Gate greift an **jeder buchenden Stelle** — bei der
[[Freie Hauptbuchung|freien Hauptbuchung]] und bei der [[VLM-Beleg-Capture|Beleg-Bestätigung]]: eine **harte
Sperre** blockiert die Buchung über das Soll-Konto, ohne Sperre wird bei Überschreitung **weich gewarnt**.

## Datenmodell

`budgets` (tenant-gescopt, ein Budget je Konto), `BudgetGrenze`-Contract, `KontoBudgetMonitor` + `BudgetGuard`.
Norm-/Plan-Bezug: *docs/budgets.md*, AI-Services-Plan §3.
