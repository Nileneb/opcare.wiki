# QM-Norm-Checkliste

Die ganzen Normen, die ein Altenheim erfüllen muss — als **datengetriebene Checkliste** im Quality-Modul.
Gleiches Muster wie die ArbZG-Engine: Norm → Anforderung → Status/Nachweis/Zuständigkeit → Erfüllungsgrad.
Kein Erfinden — die deutsche Bürokratie liefert die Liste.

![QM-Norm-Checkliste](qm-checkliste.png)

## Struktur = Abteilungs-Landkarte

Die Bereiche bilden zugleich ab, **welche Abteilungen** es gibt und **welche Daten/Nachweise** zu führen sind
(das Nebenprodukt aus der Vision [[Ein Altenheim eine App]]):

- **QB 1–6** — die Qualitätsbereiche der **QPR vollstationär** (MD-Bund): Mobilität & Selbstversorgung,
  krankheits-/therapiebedingte Anforderungen, Alltag & soziale Kontakte, besondere Bedarfe,
  bedarfsübergreifende fachliche Anforderungen, Einrichtungsorganisation & QM.
- **Hygiene & Infektionsschutz** (§§ 6/20/23/43 IfSG) · **Datenschutz** (Art. 28/30/32/37 DSGVO) ·
  **Arbeits- & Brandschutz** (§ 5 ArbSchG, DGUV V3, DIN 14096) · **Hauswirtschaft & Verpflegung**
  (LMHV/HACCP, LMIV-Allergene, DGE) · **Haustechnik & Instandhaltung** (DIN 31051, TrinkwV, MPBetreibV) ·
  **Verwaltung & Heimrecht** (WBVG, § 630f BGB, Landesheimrecht).

## Funktion

- **Erfüllungsgrad** je Bereich und gesamt (Fortschrittsbalken).
- Je Anforderung: **Status** (offen / in Arbeit / erfüllt / nicht zutreffend), **Nachweis**, **Zuständig**,
  **Fällig am** — bei „erfüllt" wird das Prüfdatum gesetzt.
- **Gesetzestext-Link** je norm-verankerter Anforderung (gesetze-im-internet.de / DSGVO).
- **Eigene Anforderungen** ergänzbar; der ~45-Punkte-Startkatalog ist je Einrichtung erweiterbar.

## Architektur

Domäne `App\Domains\Quality`: `QmRequirement` (tenant-scoped, editierbar) ← seed `QmKatalogDefaults`
(norm-verankerter Startsatz). `QmBereich`/`QmStatus`-Enums. Mandantentrennung + Policy (admin/PFK).
Erweitern = ein Eintrag im Katalog. Details im Repo: `docs/vision-ein-altenheim-eine-app.md`.
