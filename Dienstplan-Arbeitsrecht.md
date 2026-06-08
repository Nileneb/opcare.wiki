# Dienstplan & Arbeitszeit-Compliance (ArbZG)

Der Wochen-Dienstplan prüft jede Dienstzuweisung **live gegen das Arbeitszeitgesetz** — über ein
editierbares, einrichtungseigenes Regelwerk. Ziel ist Planungs-Unterstützung, **keine Rechtsberatung**.

## Wochen-Dienstplan mit Live-Prüfung

Mitarbeitende × 7 Tage, Zuweisung direkt in der Zelle. Das Konformitätspanel zeigt je Woche die
arbeitsrechtlichen Befunde; offene Verstöße werden oben als „… offen" gezählt.

![Dienstplan](dienstplan.png)

**Geprüfte Regeln (Default, alle editierbar):**

| Paragraph | Regel | Schwelle (Default) |
|---|---|---|
| § 3 ArbZG | Tägliche Höchstarbeitszeit | 10 h (Hinweis ab 8 h) |
| § 3 ArbZG | Wöchentliche Höchstarbeitszeit | 48 h (24-Wochen-Schnitt) |
| § 5 ArbZG | Ununterbrochene Ruhezeit | 11 h (Pflege-Ausnahme 10 h) |
| §§ 9–11 ArbZG | Sonntagsbeschäftigung | Pflege-Ausnahme + Ersatzruhetag |
| § 4 ArbZG | Ruhepausen | ≥ 30 min ab 6 h, ≥ 45 min ab 9 h — **in der Zeiterfassung geprüft** |

Nachtdienste über Mitternacht werden als zusammenhängendes Intervall behandelt.

### § 4 Ruhepausen — auf der Ist-Zeit geprüft

![§ 4-Pausenprüfung in der Zeiterfassung](zeiterfassung.png)

Im geplanten Dienstplan sind keine Pausen hinterlegt; der Plan-Befund verweist deshalb auf die Zeiterfassung statt
„bestanden" vorzutäuschen. Die **Pause ist aber erfasst** (`Zeitbuchung.pause_minuten`) — daher prüft die
**Zeiterfassung § 4 ArbZG direkt auf der tatsächlichen Arbeitszeit**: je Buchung wird die nach Brutto-Arbeitszeit
erforderliche Mindestpause (≥ 30 min ab 6 h, ≥ 45 min ab 9 h) gegen die erfasste Pause geprüft und farblich
ausgewiesen (`§ 4 ✓` / `§ 4 Pause zu kurz`); zu kurze Pausen werden je Woche aufsummiert. Nachtschichten über
Mitternacht werden brutto korrekt bemessen.

## Dokumentierte § 14-Begründungen

In der Pflege darf der Arbeitsplatz nicht verlassen werden, wenn die Nachfolgekraft ausbleibt — ein
**zwingender Grund nach § 14 ArbZG** (außergewöhnliche Fälle). Ein offener Verstoß lässt sich direkt am
Befund mit einem dokumentierten Grund belegen. Der Verstoß **bleibt** ein Verstoß, ist aber nachvollziehbar
dokumentiert (wer, wann, warum) — im Screenshot oben: Sandra Vogts Ruhezeit-Verstoß ist „begründet", Tom
Bergers bleibt offen.

## Regel-Editor — Zugriff aufs Arbeitsrecht

Schwellwerte, Schwere, Aktivierung und eine einrichtungsinterne Notiz sind je Regel anpassbar
(Tarif-/Betriebsvereinbarungen können abweichen). Jede Regel zeigt das **Wortlaut-Zitat** und verlinkt den
**amtlichen Gesetzestext** (gesetze-im-internet.de). „Auf Standard zurücksetzen" stellt den abgeleiteten
ArbZG-Default wieder her.

![Arbeitsrecht-Regeln](arbeitsrecht.png)

## Architektur

`ComplianceRule` (DB, tenant-scoped, editierbar) ← seed `ArbeitszeitgesetzDefaults` → `WorkingHoursAnalyzer`
liefert `ComplianceFinding[]`; `ComplianceReporter` reichert sie mit `ComplianceJustification` (§ 14) an.
Die Regeln sind **Daten, keine Hartkodierung** — neue Regel = Default-Eintrag + Analyzer-Zweig + Test.
Details: `docs/arbeitszeit-compliance.md` im Repo.
