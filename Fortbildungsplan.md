# Fortbildungsplan (QPR QB6)

Regelmäßige Fortbildung ist Qualitätskriterium (QPR QB6, § 132a SGB V, Landesheimrecht). OPCare macht die
**Fortbildungspflicht des Trägers operativ** — als Nachweis-mit-Frist je Mitarbeiter:in, mit einer
Pflicht-Themen-Matrix als Status auf einen Blick.

![Fortbildungsplan](fortbildung.png)

## Pflicht- vs. fachliche Themen

Pflichtthemen wiederholen sich in festen Intervallen — Hygiene, Datenschutz, Brandschutzunterweisung und
Reanimation jährlich, Gewaltprävention alle zwei Jahre. Fachliche Themen (Sturz, Dekubitus, Schmerz, Demenz,
Ernährung, Palliativ, Kinästhetik …) sind anlassbezogen ohne Wiederholungspflicht. Abgegrenzt von den
[[Arbeitsschutz Nachweise]] (Unterweisung/Vorsorge/Erste Hilfe) und dem
[[Skill Baum Berechtigungsmatrix|Skill-Baum]] (formale Qualifikationen).

## Auffrischungs-Ampel & Pflicht-Matrix

Eine Fortbildung ist *geplant* (grau) oder *absolviert*. Bei Pflichtthemen ergibt sich aus dem Absolvier-Datum +
Intervall die **Auffrischungs-Fälligkeit** (überfällig rot, bald fällig gelb, sonst grün). Die **Pflicht-Themen-
Matrix** zeigt je Mitarbeiter:in × Pflichtthema den jüngsten Nachweis — **ein nie absolviertes Pflichtthema ist
rot („fehlt")**. Die Summe der Lücken ist der Handlungsbedarf des Trägers.

## Datenmodell

`Fortbildung` je Benutzer (Thema, Titel, Anbieter, geplant/absolviert, Umfang, Pflicht + Intervall), Domain
`Personnel`, tenant-gescopt, nur Leitung. Recherche + Norm-Mapping: *docs/fortbildungsplan.md*.
