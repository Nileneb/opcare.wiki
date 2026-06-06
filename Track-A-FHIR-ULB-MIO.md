# Track A — FHIR & ÜLB-MIO (Daten-Konformität)

**Quelle:** PIO Überleitungsbogen `kbv.mio.ueberleitungsbogen` 1.0.0 (FHIR R4; Deps `kbv.basis 1.3.0`,
`de.basisprofil.r4 1.3.2`). Das ist der veröffentlichte FHIR-MIO der Pflegeüberleitung — ein exakt
normiertes Anforderungsprofil als beste verfügbare Spec.

## Architektur-Leitsatz

**Zukunftsfest ≠ 90 Tabellen.** Das Paket hat 90 Ressourcen-Profile (davon 59 Observation). OPCare nutzt
ein generisches Assessment-/Instrument-System + einen Vitalwert-Store + einen config-getriebenen
Status-Observation-Katalog. Codierte Einzelwerte → Katalog-Eintrag (kein neues Table); Score-Panels →
Instrument seeden; eigene Ressourcentypen → eigener Mapper.

## ÜLB-konforme Composition (bis zu 12 Sektionen)

Das Document-Bundle ist **voll `KBV_PR_MIO_ULB_Bundle`-konform**. Das Sektions-Slicing ist **closed** +
per `code.coding` diskriminiert — **nur `pflegegrad` ist Pflicht**, alle anderen Sektionen optional. Jede
Sektion hat ein fixes Profil, eine fixe `code.coding` und einen fixen `section.title`; `section.text` ist
verboten (Verlauf → `Composition.text`-Narrativ).

| ÜLB-Sektion (Slice) | OPCare-Quelle | FHIR-Wrapper → Leaf |
|---|---|---|
| `pflegegrad` (Pflicht) | Resident.pflegegrad | **Care_Level**-Observation (Beantragungsstatus, OPS) |
| `vitalparameter` | VitalReading | **DiagnosticReport** → Vital-Observations (7 Arten) |
| `probleme` | ResidentDiagnosis (ICD-10-GM) | **Presence_Problems** → Condition |
| `allergienUndUnvertraeglichkeiten` | ResidentAllergy | **Presence_Allergies** → AllergyIntolerance |
| `medikationsplan` | Prescription | **Information_Medicines** → MedicationStatement + Medication |
| `funktionsbeurteilungen` | Barthel-Index (Assessment) | **Presence_Functional_Assessment** → Assessment_Free |
| `pflegerischeMassnahme` | CareMeasure | **Procedure** (je Maßnahme) |
| `orientierungPsyche` | ResidentStatusObservation (Bewusstsein) | **Cognitive_Awareness** (valueCodeableConcept) |
| `harn-/stuhlkontinenzDifferenzierteEinschaetzung` | ResidentStatusObservation | **Continence_Differentiated_Assessment** |
| `qualitativeBeschreibungAtmung` | ResidentStatusObservation (Atmung) | **Qualitative_Description_Breathing** (valueString) |
| `ernaehrung` | ResidentStatusObservation (Kostform/Form) | **Presence_Information_Nutrition** (Detail im Narrativ) |
| `medizinprodukte` | ResidentDevice | **Relevant_Information_Medical_Devices** → DeviceUseStatement → Device |
| `patientenAdressbuch` | ResidentContact | **RelatedPerson_Contact_Person** |

Dazu die dokumentierende Einheit (Organization/Practitioner/PractitionerRole) + ÜLB-Patient. Die letzten
beiden Sektionen erscheinen nur, wenn Hilfsmittel bzw. Kontaktpersonen erfasst sind.

Validierung (CI, **blockierend**): amtlicher HL7-Validator gegen FHIR R4 + `de.basisprofil.r4#1.5.0` +
`kbv.mio.ueberleitungsbogen#1.0.0` → **0 errors**, plus expliziter `-profile KBV_PR_MIO_ULB_Bundle`-Check.

**Kern-Backlog erledigt (Schritt 9, 2026-06-06):** Status-Beobachtungen, Medizinprodukte und Angehörige sind
verdrahtet. Genuin offen (alle optional): Drainage/Atemwegszugang, gradDerBehinderung, Patientenwunsch,
gesetzliche Betreuung strukturiert, `Observation_Relatives_Notified` (Ereignis ≠ Präferenz), Mitgabe-Flags
sowie die bewusst zurückgestellte codierte Tiefe (SNOMED-`Device.type.coding`) — Register in `INBETRIEBNAHME.md §3a`.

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
- **Konform (im Gate erzwungen):** Patient, Condition, AllergyIntolerance, Device, MedicationStatement+Medication,
  Vital-Observations (7), Organization/Practitioner/PractitionerRole.
- **Schritt 8 (FINAL, ERREICHT): Composition + Bundle voll ÜLB-konform (0 errors).**
  **Schlüssel-Erkenntnis:** das Composition-Sektions-Slicing ist **closed** + per `code.coding` diskriminiert —
  **nur `pflegegrad` ist Pflicht (min=1)**, alle 40 anderen Sektionen optional. Das reduziert den vermeintlich
  „großen Block" auf einen erreichbaren Spine + optionale Wrapper (statt ≈10 Pflicht-Mapper). Jede Sektion:
  fixes Profil + fixe `code.coding` + **fixer `section.title`** (z. B. „Vitalzeichen und Körpermaße");
  `section.text` verboten → Verlauf ins `Composition.text`-Narrativ; `Composition.type` fix SNOMED 721919000.
  - `pflegegrad` → **Care_Level** (Pflicht-Ext Beantragungsstatus; OPS-Wert + Pflegegradstatus bei Grad, obs-9/-11)
  - `vitalparameter` → **DiagnosticReport** über die konformen Vital-Observations
  - `probleme`/`allergien`/`medikationsplan`/`funktionsbeurteilungen` → **generischer Presence/Information-Mapper**
    (`naehereInformationen`-Ext → Condition/AllergyIntolerance/MedicationStatement/Assessment_Free)
  - `pflegerischeMassnahme` → **Procedure** (code.text, `status` fix `completed`)

  Wichtig: `Assessment_Free.performer` akzeptiert nur **Practitioner** (nicht PractitionerRole). Document-
  Reachability: nicht wrappbare Leaves liegen nicht mehr lose im Bundle.
- **Schritt 9 (erledigt, 2026-06-06): optionaler Sektions-Backlog verdrahtet** — 5 weitere slice-konforme
  Sektionen, je gegen das ÜLB-IG auf **0 errors** validiert + Feature-Test:
  - **Status-Beobachtungen** (`StatusObservationMapper`, aus `ResidentStatusObservation`): Bewusstsein →
    `orientierungPsyche` (Cognitive_Awareness), Harn-/Stuhlkontinenz → Continence_Differentiated_Assessment
    (gebundene SNOMED-ValueSets), Atmung → `qualitativeBeschreibungAtmung` (valueString), Kostform/Form →
    `ernaehrung` als aggregierte `Presence_Information_Nutrition`.
  - **Medizinprodukte** (`MedicalDeviceMapper`): `Relevant_Information_Medical_Devices` (Presence) → Has_Member
    → je `DeviceUseStatement → Device` (Basis-Variante: `Device.type.text`).
  - **Angehörige** (`RelatedPersonMapper`): `patientenAdressbuch` → `RelatedPerson_Contact_Person`.
  - Bewusst NICHT geclaimt (erfundene Aussage vermieden): `Observation_Relatives_Notified`, SNOMED-codierte
    `Device.type.coding`, Orientierungs-4-Komponenten-Profil. Register: `INBETRIEBNAHME.md §3a`.
- **Reihenfolge-Muster:** Profil introspizieren (fixe code.coding/title, value-ValueSet) → Wrapper + Leaf →
  Kandidat gegen ÜLB-IG iterieren → Sektion in `CompositionMapper::SECTIONS` + Exporter verdrahten → Gate.
- **Tooling-Hinweis:** `kbv.basis 1.3.0` erzeugt im aktuellen Validator einen bekannten Snapshot-Fehler
  (`Same id 'Observation.dataAbsentReason'`) — KBV/Validator-Inkompatibilität, nicht unsere Daten.

## Screenshots

### Bewohner-Detail (Erfassungs-Cards mit Sprung-Navigation + „→ ÜLB-Export"-Affordanz)
Status-Beobachtungen, Medizinprodukte und Angehörige tragen jeweils ein „→ ÜLB-Export"-Badge; die
Status-Chips zeigen ihre ÜLB-Sektion (Bewusstsein/Orientierung, Kontinenz, Ernährung, Atmung).
![Bewohner-Detail](resident-show.png)

### Barthel-Index — Funktionsassessment (rendert ohne UI-Code über die generische Engine)
![Barthel-Index](barthel-assessment.png)

### Assessment-Verlauf
![Assessment-Verlauf](assessment-verlauf.png)
