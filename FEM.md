# Freiheitsentziehende Maßnahmen (§ 1831 BGB)

Rechtssicherer Genehmigungs- und Fristen-Workflow für FEM (Bettgitter, Gurt, abgeschlossene Tür, sedierende
Medikation …) — mit dokumentationspflichtigen milderen Mitteln und einer Ampel an der gerichtlichen Befristung.

![Freiheitsentziehende Maßnahmen](fem.png)

## Funktion

- **Mildere Mittel zuerst** (Werdenfelser Weg / Ultima Ratio): Auswahl geprüfter Alternativen + Pflicht-Begründung,
  warum sie nicht ausreichen — vor dem Anlegen erzwungen.
- **Genehmigungsweg**: beantragt → gerichtlich genehmigt (mit Aktenzeichen, Gericht, Beschlussdatum, **Befristung**);
  alternativ Bewohner-Einwilligung, Notfall (nachzuholen) oder ohne Genehmigung (Eskalation).
- **Befristungs-Ampel** (FamFG § 329, max. 1–2 Jahre): grün → gelb (Überprüfung in ≤ 30 Tagen) → rot (abgelaufen,
  darf nicht fortgeführt werden). Der Kopf zeigt „X mit Handlungsbedarf".
- **Überwachungsprotokoll** (Kontrolle/Vitalzeichen, Indikationsprüfung) und **Beendigung** mit Grund.
- **Dokumente** (ärztliches Attest, Gerichtsbeschluss) werden an den Fall angehängt (nutzt das Datei-Modul, Strang A).

## Architektur

Domäne `App\Domains\Quality`: `FemArt`/`FemEinwilligung`-Enums, `FemFall` (HasMedia, Status/Ampel-Logik) + `FemProtokoll`,
Livewire `FemUebersicht` (Route `/qualitaet/fem`, Rollen admin/pflegefachkraft). Komponiert Strang A (Dokument-Upload)
+ das Ampel-/Fristen-Muster (Strang C). Recherche-Strang E der [[Norm Recherche Backlog]]-Umsetzung.
