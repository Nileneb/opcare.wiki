# Track A — FHIR & ÜLB-MIO (Daten-Konformität)

**Quelle:** PIO Überleitungsbogen `kbv.mio.ueberleitungsbogen` 1.0.0 (FHIR R4; Deps `kbv.basis 1.3.0`,
`de.basisprofil.r4 1.3.2`). Das ist der veröffentlichte FHIR-MIO der Pflegeüberleitung — ein exakt
normiertes Anforderungsprofil als beste verfügbare Spec.

## Architektur-Leitsatz

**Zukunftsfest ≠ 90 Tabellen.** Das Paket hat 90 Ressourcen-Profile (davon 59 Observation). OPCare nutzt
ein generisches Assessment-/Instrument-System + einen Vitalwert-Store + einen config-getriebenen
Status-Observation-Katalog. Codierte Einzelwerte → Katalog-Eintrag (kein neues Table); Score-Panels →
Instrument seeden; eigene Ressourcentypen → eigener Mapper.

## Umgesetzte Sektionen (13)

| ÜLB-Sektion | OPCare-Quelle | FHIR-Ressource |
|---|---|---|
| Diagnosen | ResidentDiagnosis (ICD-10-GM) | Condition |
| Allergien | ResidentAllergy | AllergyIntolerance |
| Medikation | Prescription (PZN/ATC) | MedicationStatement |
| Pflegeplan | CareMeasure | CarePlan |
| Vitalwerte | VitalReading (inkl. Körpergröße) | Observation (LOINC) |
| Funktionsbeurteilungen | Barthel-Index (Assessment) | Observation survey + hasMember |
| Bewusstsein / Kontinenz / Ernährung / Atmung | StatusObservation-Katalog | Observation (SNOMED) |
| Medizinprodukte | ResidentDevice | Device |
| Angehörige | ResidentContact | RelatedPerson |
| Verlauf | CareReport | Composition-Narrativ |

Validierung (CI): amtlicher HL7-Validator gegen FHIR R4 + `de.basisprofil.r4#1.5.0` → **0 errors**.

## Phase 6 — ÜLB-Vollkonformität (iterativ)

- **Schritt 1 (erledigt):** nicht-blockierender ÜLB-Konformitäts-Job im `fhir-validate`-Workflow macht
  den Backlog sichtbar, ohne das grüne Basis-Gate zu brechen.
- **Schritt 2 (erledigt):** **Patient** ist ÜLB-konform (`meta.profile` = `KBV_PR_MIO_ULB_Patient`,
  Name als family/given). Das Base-Gate lädt das ÜLB-Paket mit → das geclaimte Profil wird im
  **blockierenden** Gate erzwungen; Gesamt-Bundle weiter 0 errors.
- **Schritt 3 (erledigt):** **Condition (Diagnose)** ÜLB-konform — verificationStatus + CodeSystem-Versionen
  + ICD-10-GM-Version, `recordedDate`→`onsetDateTime`. Bundle weiter 0 errors.
- **Schritt 4 (erledigt):** **Device (Medizinprodukt)** ÜLB-konform — Pflicht-Extension Terminologie-Assoziation
  (SNOMED), `status`/`note` entfernt. Bundle 0 errors.
- **Schritt 5 (erledigt):** **Dokumentierende Einheit** (Organization ← PractitionerRole → Practitioner, aus dem
  Tenant) einmal je Bundle als Pflicht-`recorder` — damit **AllergyIntolerance** ÜLB-konform. Diese Einheit wird
  künftig auch `performer` (Observations) + `author` (Composition). Bundle 0 errors.
- **Schritt 6 (erledigt):** **Vital-Observations** (7 Arten: Gewicht, Größe, Blutdruck, Puls, SpO2, Atemfrequenz,
  Blutzucker) ÜLB-konform — SNOMED+LOINC-Coding, performer, fixe Einheiten. Bundle 0 errors.
- **Schritt 7 (erledigt):** **MedicationStatement + Medication** ÜLB-konform (medicationReference statt inline).
- **Konform bisher:** Patient, Condition, Device, AllergyIntolerance, Organization/Practitioner/PractitionerRole,
  Vital-Observations (7), MedicationStatement+Medication.
- **Schritt 7 (erledigt):** **MedicationStatement + Medication** (medicationReference statt inline).
- **Konform (im Gate erzwungen):** Patient, Condition, AllergyIntolerance, Device, MedicationStatement+Medication,
  Vital-Observations (7), Organization/Practitioner/PractitionerRole.
- **Schritt 8 (final, GROSSER BLOCK — präzise charakterisiert, bewusst nicht halbfertig geclaimt):**
  **Composition + Bundle**. Empirisch geprüft: die ÜLB-Composition referenziert **nicht** die Blatt-Ressourcen
  direkt, sondern verlangt eine eigene **Sektions-Wrapper-Schicht** —
  - `vitalparameter` → **DiagnosticReport** (bündelt die Vital-Observations)
  - `allergien`/`funktionsbeurteilungen`/`medizinprodukte`/Kontinenz/Atmung → je eigene **Presence-/Wrapper-Observation**
  - `pflegerischeMassnahme` → **Procedure** (nicht CarePlan)
  - `pflegegrad` → Care_Level-Observation **mit Beantragungsstatus-Extension**; Sektionstitel **fix**, Slicing geschlossen.

  Das ist ≈10 neue Mapper + DiagnosticReport/Procedure — vergleichbar mit dem gesamten Blatt-Aufwand. Wurde
  empirisch validiert und **sauber zurückgerollt** (Gate bleibt grün, 0 errors), bleibt als nächster großer Block.
  Die generische Composition (deutsche Titel) bleibt bis dahin valides FHIR.
- **Gemessenes Gap (Bundle-Ebene):** `Bundle.meta` (ÜLB verlangt `meta.profile`) + Constraint
  „genau eine ÜLB-konforme Composition". Jeder Fehler ist ein Tor zu tieferen Anforderungen
  (meta.profile je Ressource → KBV-Basisprofile → Slices/Identifier).
- **Reihenfolge:** Inhalte konform machen → dann `meta.profile` sektionsweise claimen.
- **Tooling-Hinweis:** `kbv.basis 1.3.0` erzeugt im aktuellen Validator einen bekannten Snapshot-Fehler
  (`Same id 'Observation.dataAbsentReason'`) — KBV/Validator-Inkompatibilität, nicht unsere Daten.

## Screenshots

### Bewohner-Übersicht (Erfassungs-Cards: Diagnosen, Allergien, Einschätzungen, Medizinprodukte, Angehörige)
![Bewohner-Übersicht](resident-show.png)

### Barthel-Index — Funktionsassessment (rendert ohne UI-Code über die generische Engine)
![Barthel-Index](barthel-assessment.png)

### Assessment-Verlauf
![Assessment-Verlauf](assessment-verlauf.png)
