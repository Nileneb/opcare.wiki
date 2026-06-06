# Skill-Baum, Berechtigungsmatrix, Delegation & Beauftragten-Register (Spec)

Recherche + Design — **noch nicht implementiert**. „Wer darf was" ist in Deutschland exakt geregelt; diese Spec
führt Skill-Baum, Berechtigungsmatrix, Delegation und das Beauftragten-Register zusammen und verankert sie in den
vorhandenen Bausteinen (Nachweis-mit-Frist-Ampel, Datei-Upload). Volldoku im Repo:
`docs/skill-baum-berechtigungsmatrix-spec.md`.

## Rechtliche Leitplanken
- **Vorbehaltsaufgaben § 4 PflBG**: SIS/Pflegeplanung/Assessment nur von Pflegefachkräften abzeichenbar.
- **Behandlungspflege LG1/LG2 (§ 132a SGB V)**: Hilfskräfte nur mit LG-Schein + Delegation.
- **Delegation ärztlicher Tätigkeiten**: Anordnungs- vs. Durchführungsverantwortung + Übernahmeverschulden.
- **Beauftragte/befähigte Personen**: Hygiene, Brandschutz, Sicherheit, Ersthelfer, Datenschutz, Medizinprodukte,
  Praxisanleiter, HACCP — und in der Haustechnik **Elektrofachkraft + Leiterbeauftragte:r (DGUV 208-016) + befähigte
  Person (TRBS 1203)**. Jede mit Qualifikation + Auffrischungsfrist.

## Modell (Kurzfassung)
1. **Kompetenz-Katalog** (Skill-Baum mit Voraussetzungen/DAG, Gültigkeit/Auffrischung) + **Mitarbeiter-Kompetenz**
   (Frist → dieselbe Ampel wie die Arbeitsschutz-Nachweise).
2. **Tätigkeitskatalog + Berechtigungsmatrix** (Tätigkeit → Mindestqualifikation + erforderliche Zusatzkompetenz +
   delegierbar + Vorbehalt/Arzt-Anordnung) mit vier Verb-Rollen: anordnen · delegieren · durchführen · abzeichnen.
3. **Delegation** — ein generisches Modell für Pflege (Arzt→PF, bewohnerbezogen) **und** Haustechnik (Betreiber→EFK,
   anlagenbezogen) **und** Küche (HACCP).
4. **Beauftragten-Register** — benannte Person je Pflicht-Rolle, Frist-Ampel + Compliance-Gate (z. B. Ersthelfer-Quote),
   MD-Export.

## Wiederverwendung
Ein Muster — „Katalog → Person-Zuordnung mit Frist → Berechtigungs-/Delegationsprüfung" — für Pflege, Haustechnik,
Küche, Verwaltung. Nutzt die Querschnitts-Bausteine [[Arbeitsschutz Nachweise]] (Frist-Ampel) und [[Dokumente Dateien]]
(Nachweis-Dokumente). Teil der [[Norm Recherche Backlog]]-Linie.

---

## ✅ Umgesetzt (2026-06-06): Schritte 1–4

Skill-Baum, Berechtigungsmatrix (`Befugnis`-Service), generische Delegation und Beauftragten-Register sind
implementiert, getestet und unter **Skill-Baum / Berechtigungen / Beauftragte** (Leitungs-Nav) erreichbar.

### Skill-Baum (`/personal/kompetenzen`)
![Skill-Baum](skill-baum.png)

### Berechtigungsmatrix + Delegation (`/personal/berechtigungen`)
![Berechtigungsmatrix](berechtigungen.png)

### Beauftragten-Register (`/personal/beauftragte`)
![Beauftragten-Register](beauftragte.png)

---

## Recherche: Zuständigkeit & reglementierte Berufe (2026-06-06)

- **IHK ist NICHT zuständig** für Pflege-Qualifikationen — das ist Bundesrecht (PflBG/PflAPrV) mit staatlicher
  Prüfung durch Landesbehörden. IHK nur für kaufmännische Aufstiegsfortbildung (Fachwirt:in/Betriebswirt:in
  Gesundheits- und Sozialwesen, AEVO) → im Katalog als optionale Zusatzqualifikation `fachwirt_gesundheit_ihk`.
- Korrekter Begriff: **reglementierte Berufe** (EU-RL 2005/36/EG). Es gibt **keine** zentrale, maschinenlesbare
  „Berechtigungstabelle" — „wer darf was" verteilt sich auf § 4 PflBG (Vorbehalt), G-BA HKP-/§ 63-Richtlinie,
  das **BEEP-Gesetz ab 1.1.2026** (eigenständige Heilkunde: Wunde/Diabetes/Demenz), § 132a SGB V und Landesrecht.
  → opcare pflegt den Katalog **kuratiert** (datengetriebene Defaults), nicht aus einer Behörden-API.
- **Skill-Baum erweitert** um die gängigen anerkannten Qualifikationen (DKG-Fachweiterbildungen, DDG-Diabetes,
  DGCC-Case-Management, DGEM-Ernährung, Bobath, Validation, DNQP-Beauftragte, Einrichtungsleitung, IHK-Fachwirt,
  B.Sc. heilkundlich). Voraussetzungen als DAG. Details: Repo `docs/pflege-qualifikationen-zustaendigkeit.md`.
