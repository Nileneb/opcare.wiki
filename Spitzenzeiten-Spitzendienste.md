# Übergangs-/Spitzendienste

Der § 113c-Betreuungsschlüssel ist wochenbezogen — der Personalbedarf ist aber zu **Mahlzeiten** und in der
**Morgen-Grundpflege** deutlich höher. opcare ergänzt deshalb eine **Spitzenzeit-Sicht** mit konkreten Vorschlägen
für kurze Spitzendienste.

![Spitzenzeiten & Spitzendienste](spitzenzeiten.png)

## Bedarfs-Fenster mit Soll-Personenzahl

Tageszeitliche Fenster (vorbefüllt: Morgendliche Grundpflege, Frühstück, Mittagessen, Abendversorgung) tragen je
eine **Soll-Personenzahl** und sind je Einrichtung editierbar (auch „nur werktags"). Sie ergänzen den
wochenbezogenen [[Betreuungsschluessel Schichtregeln|§ 113c-Schlüssel]] um eine Tageszeit-Sicht — ohne die
bundeseinheitliche VZÄ-Berechnung zu verändern.

## Deckungsmatrix & Vorschläge

Für die gewählte Woche zeigt eine Matrix je Fenster × Tag, **wie viele Mitarbeitende** mit überlappender Schicht
anwesend sind (Ist) gegenüber dem Soll, mit Ampel (gedeckt grün, eine Person fehlt gelb, ≥ 2 rot). Die Überlappung
ist minutenbasiert und behandelt Nachtdienste über Mitternacht korrekt. Bei Unterdeckung schlägt das System konkret
vor, wo ein zusätzlicher kurzer **Spitzendienst** den Deckungsgrad verbessern würde.

## Spitzendienst-Schichten

`ShiftKind::Spitzendienst` ist eine eigene, kurze Schicht-Art. Einmal angelegt, ist sie im [[Dienstplan
Arbeitsrecht|Dienstplan]] wie jede andere Schicht zuweisbar.

## Datenmodell

`spitzenzeiten` (Domain `Scheduling`, tenant-gescopt), `SpitzenzeitAnalyzer`. Norm-Mapping:
*docs/spitzenzeiten-spitzendienste.md*.
