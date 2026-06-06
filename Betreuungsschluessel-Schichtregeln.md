# Betreuungsschlüssel (§ 113c) + ergonomische Schichtregeln

Der Dienstplan zeigt jetzt den **Personalbedarf aus dem Pflegegrad-Mix** (§ 113c SGB XI / PeBeM) als
Soll-vs-Ist-Ampel und prüft die Schichtfolge zusätzlich gegen **arbeitswissenschaftliche Empfehlungen**
(BAuA/BGHM). Beides ist der harten ArbZG-Prüfung nachgelagert und einrichtungsspezifisch einstellbar.

![Betreuungsschlüssel im Dienstplan](dienstplan-betreuungsschluessel.png)

## Betreuungsschlüssel (§ 113c SGB XI)

„Über die Pflegegrad-Bemessung haben wir eine klare Gesamtminuten-Vorgabe, die die Kasse bezahlt." Genau das
rechnet das Panel: aus dem **Pflegegrad-Mix** der belegten Bewohner × **Personalanhaltswerte** (§ 113c,
bundeseinheitlich) × Multiplikator ergibt sich der **Soll-Personalbedarf** (VZÄ → Wochenstunden, gesamt und
Fachkraft). Dem stellt es die **geplanten Ist-Stunden** aus dem Dienstplan gegenüber — als **Ampel** je Deckungsgrad.

Einstellbar je Einrichtung (Seite „Arbeitsrecht-Regeln"): Tarif-Wochenstunden (1 VZÄ), Fachkraftquote,
Nachtdienst-Schlüssel (landesrechtlich) und der PAW-Multiplikator. So bleibt alles anpassbar — auch für private
Häuser mit mehr Personal (Multiplikator > 1,0). Die PAW-Tabelle selbst ist bundeseinheitliche Konstante.

## Ergonomische Schichtregeln

Eine zweite Engine läuft nach der ArbZG-Hartprüfung über den Wochenplan (§ 6 ArbZG → gesicherte
arbeitswissenschaftliche Erkenntnisse). Bewusst **Empfehlungen** (Warnung/Hinweis), editier- und abschaltbar:

- **Max. Arbeitstage in Folge** (> 7) · **Max. Nachtdienste in Folge** (> 3)
- **Quick Return** (Spät → Früh mit zu wenig Ruhe) · **Vorwärtsrotation** (keine Rückwärtsfolge)
- **Zusammenhängende freie Tage** (Freiblock)

Damit sind die gewünschten Fälle abgedeckt: Freiblöcke, gestückelte Wochenenden, ständige Früh+Spät-Wechsel,
Nachtdienst-Häufung. Es werden nur die aktiven, implementierten Regeln ausgewertet — nichts wird stumm übersprungen.

## Architektur

Domäne `App\Domains\Scheduling\Compliance`: `PersonalbemessungDefaults`, `Betreuungsschluessel` + `StaffingAnalysis`,
`ScheduleQualityDefaults`/`ScheduleQualityAnalyzer` + `QualityFinding`, Modelle `StaffingConfig`, `ScheduleQualityRule`.
Eingebettet im Dienstplan + Editoren auf der Arbeitsrecht-Seite. Recherche-Strang B der
[[Norm Recherche Backlog]]-Umsetzung.
