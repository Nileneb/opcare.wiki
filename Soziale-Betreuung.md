# Soziale Betreuung (§ 43b SGB XI)

Die zusätzliche Betreuung und Aktivierung nach **§ 43b SGB XI** — von der Angebotsplanung bis zum
**Teilnahme-Nachweis je Bewohner**, der belegt, dass jede:r Bewohner:in das Betreuungsangebot erhält.

![Soziale Betreuung](betreuung.png)

## Funktion

- **Angebote** je Tag planen (Art: Gedächtnistraining, Musik/Singen, Bewegung, Biografiearbeit, Spaziergang,
  Religion, Hauswirtschaftliches, Fest, Einzelbetreuung …; Gruppe oder Einzel; Dauer; Leitung = Betreuungskraft).
- **Teilnahme dokumentieren** — je Angebot ankreuzen, wer teilgenommen hat (= der § 43b-Nachweis).
- **Betreuungs-Nachweis je Bewohner** — pro Monat **Einheiten + Minuten** je Bewohner; Bewohner ohne Angebot
  werden mit „noch keine Betreuung im Monat" markiert, damit niemand übersehen wird.

## Rollenbasiert

Eigene Rolle `betreuungskraft` (zusätzlich zu Pflege/Leitung). Die Betreuungskraft ist in der
[[Mitarbeiterverwaltung|Personalakte]] über die Qualifikation „Betreuungskraft (§ 43b)" erfasst.

## Architektur

Domäne `App\Domains\SocialCare`: `Betreuungsangebot` + `BetreuungsTeilnahme` (Nachweis) + `SocialCareService`
(Betreuungsbilanz je Bewohner). Tenant-scoped, getestet. Macht den QM-Checklisten-Punkt § 43b (`qb3_betreuung`)
operativ — Teil der Vision [[Ein Altenheim eine App]].
