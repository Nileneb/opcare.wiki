# Bundesland-Overrides (föderales Heimrecht)

Seit der **Föderalismusreform 2006** ist das Heimrecht **Landesrecht** — jedes der 16 Länder hat ein eigenes
Heimgesetz (Wohn-/Teilhabe-/Betreuungsqualität), das Nachtdienst, Fachkraftquote, Heimmitwirkung und
Meldepflichten regelt. opcare wählt das passende Landesrecht **automatisch aus der Einrichtungs-Adresse**.

![Heimrecht (Landesrecht)](heimrecht.png)

## Automatische Zuordnung über die Adresse

Aus der Postleitzahl der Einrichtung wird die PLZ-Leitregion → Bundesland abgeleitet (`BundeslandResolver`).
Da Leitregionen teils Landesgrenzen überschreiten, ist das ein Vorschlag, der manuell korrigierbar bleibt. Das
maßgebliche Bundesland ist das explizit gewählte, sonst das aus der PLZ abgeleitete. Je Land hinterlegt opcare das
**Landesheimgesetz** mit Kurztitel, Langtitel und amtlichem Volltext-Link als verifizierbare Norm-Quelle.

## Drei-Schichten-Modell (Norm-als-Daten)

**Bundes-Default → Landes-Override → Träger-Override.** Der Bundes-Default (50 % Fachkraftquote nach § 5 HeimPersV,
§ 113c-PAW bundeseinheitlich) wird je Land überschrieben, wo ein **verifizierter** abweichender Schlüssel normiert
ist — sonst gilt der Bundeswert. opcare **rät keine Landeswerte**: fehlt ein verifizierter Wert, weist die Seite
transparent den bundeseinheitlichen Richtwert aus, und der Träger trägt seinen Landeswert im
[[Betreuungsschluessel Schichtregeln|Betreuungsschlüssel]] ein. Diese Defaults speisen den Betreuungsschlüssel beim
ersten Anlegen automatisch.

## Datenmodell

`tenants.bundesland` (Enum `Bundesland`, Domain `Identity`), `HeimrechtRegelwerk` (Scheduling-Compliance).
Recherche + Norm-Mapping: *docs/bundesland-heimrecht.md*, Rechtsgrundlage *docs/recherche-offene-punkte-2026-06.md §8*.
