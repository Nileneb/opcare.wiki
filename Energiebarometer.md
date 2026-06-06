# Team-Energiebarometer

Ein freiwilliges Stimmungsbarometer als **Frühwarnsignal gegen Überlastung** — bewusst datensparsam und
mitbestimmungskonform, kein Leistungs-Monitoring.

![Team-Energiebarometer](energiebarometer.png)

## Freiwillig, anonym, ohne Verlauf

Jede:r Mitarbeitende setzt das eigene aktuelle Energie-Level (dreistufige Ampel: Erschöpft 🔴 / Geht so 🟡 /
Energiegeladen 🟢) und kann es jederzeit zurücknehmen. Gespeichert wird **genau ein** aktueller Wert je Person —
**kein Verlauf** (Datenminimierung, § 26 BDSG; das Modell führt bewusst kein Activity-Log). Sichtbar ist
ausschließlich der **anonyme Hausschnitt** mit Gesamt-Ampel, und das erst **ab drei Rückmeldungen**
(k-Anonymität), damit aus dem Aggregat keine einzelne Person rückschließbar ist.

## Rechtsrahmen

Freiwilligkeit nach **§ 26 BDSG**; die Einführung eines solchen Barometers ist nach **§ 87 Abs. 1 Nr. 6 BetrVG**
mitbestimmungspflichtig (Betriebsrat/Mitarbeitervertretung) — beides ist in der Oberfläche ausgewiesen.

## Datenmodell

`energielevels` (eine Zeile je Mitarbeitendem), Enum `Energiestufe`, Domain `Personnel`. Norm-Mapping:
*docs/energiebarometer.md*, Rechtsgrundlage *docs/recherche-offene-punkte-2026-06.md §9*.
