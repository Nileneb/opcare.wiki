# Team-Energiebarometer

Ein freiwilliges Stimmungsbarometer als **Frühwarnsignal gegen Überlastung** — bewusst datensparsam und
mitbestimmungskonform, kein Leistungs-Monitoring.

![Team-Energiebarometer mit Selbst-Ampel](energiebarometer.png)

## Freiwillig, anonym, ohne Verlauf

Jede:r Mitarbeitende setzt das eigene aktuelle Energie-Level (dreistufige Ampel: Erschöpft 🔴 / Geht so 🟡 /
Energiegeladen 🟢) und kann es jederzeit zurücknehmen. Gespeichert wird **genau ein** aktueller Wert je Person —
**kein Verlauf** (Datenminimierung, § 26 BDSG; das Modell führt bewusst kein Activity-Log). Sichtbar ist
ausschließlich der **anonyme Hausschnitt** mit Gesamt-Ampel, und das erst **ab drei Rückmeldungen**
(k-Anonymität), damit aus dem Aggregat keine einzelne Person rückschließbar ist.

## Persönliche Belastungs-Ampel (Mode B/C) — nur nach Team-Beschluss

Über das reine Stimmungsbarometer hinaus gibt es eine **individuelle Selbst-Ampel** und eine **Selbst-Meldung an
die Leitung**. Beide berühren § 87 Abs. 1 Nr. 6 BetrVG und sind deshalb **erst nach einem Beschluss der
Mitarbeitenden** (Voting-Modul) freigeschaltet — der Mitbestimmungsweg ist damit in der App abgebildet, kein toter
Schalter. Solange keine Freischaltung aktiv ist, erscheint statt der Ampel ein Hinweis „durch Team-Beschluss
freischaltbar".

- **Selbst-Ampel (Mode B):** ein **weicher 0-10-Slider** (interne Skalierung, Anzeige rein farblich im
  Lage-Farbverlauf — 10 = grün = gut). Subjektive Selbsteinschätzung wie das Energie-Level, **kein berechneter
  Score**. Sichtbar ist **nur der eigene Wert** — Vorgesetzte sehen ihn nie (strukturell: es existiert keine
  Query auf fremde Roh-Werte, ein Regressionstest sichert die Invariante).
- **Selbst-Meldung (Mode C):** „Überlastung an Leitung melden" erzeugt eine namentliche Meldung (zulässig, weil
  **selbst ausgelöst**) plus Benachrichtigung an die Leitung; quittiert wird sie auf dem
  [Gefährdungsbeurteilungs-Screen](Gefaehrdungsbeurteilung). **Keine automatische Personen-Überwachung** — nur per
  Knopfdruck der betroffenen Person.

Abzugrenzen vom **[Belastungs-Live-Index](Gefaehrdungsbeurteilung)** (Mode A): der berechnet die Belastung
*wohnbereichsbezogen ohne Personenbezug* aus SIS-Daten und Dienstplan und ist ohne Betriebsvereinbarung nutzbar.
Echtes Auto-Scoring je Person bleibt bewusst ungebaut (bräuchte zusätzlich eine DSFA).

## Rechtsrahmen

Freiwilligkeit nach **§ 26 BDSG**; die Einführung eines solchen Barometers ist nach **§ 87 Abs. 1 Nr. 6 BetrVG**
mitbestimmungspflichtig (Betriebsrat/Mitarbeitervertretung) — beides ist in der Oberfläche ausgewiesen. Die
persönliche Belastungs-Ampel und die Selbst-Meldung sind zusätzlich an einen angenommenen Mitarbeitenden-Beschluss
gekoppelt.

## Datenmodell

`energielevels` (eine Zeile je Mitarbeitendem), Enum `Energiestufe`, Domain `Personnel`. Persönliche Ampel/Meldung:
`persoenliche_belastungen` + `selbstmeldungen_ueberlastung` + `belastung_freischaltungen` (Domain `Arbeitsschutz`).
Norm-Mapping: *docs/energiebarometer.md* und *docs/belastung-lage-ampel-freischaltung.md*, Rechtsgrundlage
*docs/recherche-offene-punkte-2026-06.md §9*.
