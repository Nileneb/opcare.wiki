# Track A — FHIR & ÜLB-MIO (Daten-Konformität)

**Quelle:** PIO Überleitungsbogen `kbv.mio.ueberleitungsbogen` 1.0.0 (FHIR R4; Deps `kbv.basis 1.3.0`,
`de.basisprofil.r4 1.3.2`). Das ist der veröffentlichte FHIR-MIO der Pflegeüberleitung — ein exakt
normiertes Anforderungsprofil als beste verfügbare Spec.

## Architektur-Leitsatz

**Zukunftsfest ≠ 90 Tabellen.** Das Paket hat 90 Ressourcen-Profile (davon 59 Observation). OPCare nutzt
ein generisches Assessment-/Instrument-System + einen Vitalwert-Store + einen config-getriebenen
Status-Observation-Katalog. Codierte Einzelwerte → Katalog-Eintrag (kein neues Table); Score-Panels →
Instrument seeden; eigene Ressourcentypen → eigener Mapper.

## ÜLB-konforme Composition (29 Sektionen, Gruppen A–D abgeschlossen)

Das Document-Bundle ist **voll `KBV_PR_MIO_ULB_Bundle`-konform**. Das Sektions-Slicing ist **closed** +
per `code.coding` diskriminiert (NICHT *ordered* → Sektions-Reihenfolge im Exporter frei) — **nur `pflegegrad`
ist Pflicht**, alle anderen Sektionen optional. Jede Sektion hat ein fixes Profil, eine fixe `code.coding` und
einen fixen `section.title` (KBV-Tippfehler inklusive, z. B. „Isoation", „Empfehung"); `section.text` ist
verboten (Verlauf → `Composition.text`-Narrativ).

Stand 2026-06-08 ist **jeder im stationären Kontext erfassbare ÜLB-Datenpunkt mit einem UI-Erfassungspfad
abgedeckt** — 29 slice-konforme Sektionen im Demo-Bundle:

| ÜLB-Sektion(en) | OPCare-Quelle | FHIR-Wrapper → Leaf |
|---|---|---|
| `pflegegrad` (Pflicht) | Resident.pflegegrad | **Care_Level** (Beantragungsstatus, OPS) |
| `vitalparameter` | VitalReading | **DiagnosticReport** → Vital-Observations (7 Arten) |
| `probleme` | ResidentDiagnosis (ICD-10-GM) | **Presence_Problems** → Condition |
| `allergienUndUnvertraeglichkeiten` | ResidentAllergy | **Presence_Allergies** → AllergyIntolerance |
| `medikationsplan` | Prescription | **Information_Medicines** → MedicationStatement + Medication |
| `funktionsbeurteilungen` | Barthel-Index | **Presence_Functional_Assessment** → Assessment_Free |
| `pflegerischeMassnahme` | CareMeasure | **Procedure** (je Maßnahme) |
| `orientierungPsyche` | StatusObservation (Bewusstsein) | **Cognitive_Awareness** |
| `harn-/stuhlkontinenzDifferenzierteEinschaetzung` | StatusObservation | **Continence_Differentiated_Assessment** |
| `qualitativeBeschreibungAtmung` | StatusObservation (Atmung) | **Qualitative_Description_Breathing** (valueString) |
| `atemwegszugang` / `atmungsunterstuetzung` | StatusObservation | **Respiratory_Access** / **Respiratory_Support** |
| `harnableitung` / `stuhlableitung` | StatusObservation (Typ + Anlagedatum) | **Urinary_/Fecal_Drainage** (Insertion_Date-Ext) |
| `zeitpunktLetzteMiktion` / `zeitpunktLetzterStuhlgang` | StatusObservation (datetime) | **Last_Micturition** / **Last_Bowel_Movement** |
| `raeumlicheIsolation` / `patientenwunsch` / `auffaelligesVerhalten` | StatusObservation | **Isolation_Necessary** / **Wish** / **Striking_Behavior** |
| `gradDerBehinderung` | StatusObservation | **Degree_Of_Disability_Available** |
| `krankenhausaufenthalt` | ResidentHospitalStay | **Encounter_Hospital_Stay** (nur period.end) |
| `empfehlung` | ResidentRecommendation | **CarePlan_Recommendation_Receiving_Institution** |
| `mitgabeKrankenkassenkarte` / `zuzahlungsbefreiung` | StatusObservation | **Health_Insurance_Card_Given** (boolean) / **Copayment_Exemption** |
| `benachrichtigungVonAn-undZugehoerigen` | StatusObservation | **Relatives_Notified** |
| `ernaehrung` | StatusObservation (Kostform/Form) | **Presence_Information_Nutrition** (Detail im Narrativ) |
| `medizinprodukte` | ResidentDevice | **Relevant_Information_Medical_Devices** → DeviceUseStatement → Device |
| `patientenAdressbuch` | ResidentContact | **RelatedPerson_Contact_Person** |

Dazu die dokumentierende Einheit (Organization/Practitioner/PractitionerRole) + ÜLB-Patient. Jede optionale
Sektion erscheint nur, wenn die zugehörigen Daten erfasst sind.

Validierung (CI, **blockierend**): amtlicher HL7-Validator gegen FHIR R4 + `de.basisprofil.r4#1.5.0` +
`kbv.mio.ueberleitungsbogen#1.0.0` → **0 errors**, plus expliziter `-profile KBV_PR_MIO_ULB_Bundle`-Check.

**Vollständigkeits-Programm A–D abgeschlossen (2026-06-08).** Genuin offen sind nur noch Sektionen ohne
eigenständigen Erfassungs-Datenpunkt: Cross-Record-Aggregate sowie optionale Cross-Links, die kein
stationärer Anwender separat erfasst (z. B. `Procedure_Isolation` — die Sektion ist durch
`Observation_Isolation_Necessary` erfüllt; `Encounter_Current_Location`, `DocumentReference_ePa`). Diese sind
bewusst nicht gebaut (kein „built-but-unused"), ehrlich vermerkt in `docs/specs/2026-06-05-ulb-mio-gap.md`.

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
- **Schritt 10 (erledigt, 2026-06-08): Vollständigkeits-Programm A–D** — „jeder spec'd ÜLB-Datenpunkt braucht
  einen Erfassungspfad". 14 weitere slice-konforme Sektionen, je amtlicher Validator **0 errors** + Test:
  - **Increment 1 / Gruppe A:** Atemwegszugang, Atmungsunterstützung, räumliche Isolation, Patientenwunsch,
    auffälliges Verhalten, Grad der Behinderung. Neue Mapper-Kinds `codeable_text` (Freitext→valueCodeableConcept
    ohne erzwungene SNOMED-Codierung).
  - **Gruppe B:** Zeitpunkt letzte Miktion/letzter Stuhlgang (Kind `datetime` = valueDateTime, **kein** effective[x]);
    Harn-/Stuhlableitung (Kind `coded_insertion_date`). *Drainage-Erkenntnis:* die Pflicht-Extension
    `Insertion_Date` ist KEIN Datum, sondern ein fixes Label-Coding auf `effectivePeriod.start` — das Datum steht in
    `start`. Kein neues Schema (wert_code=Typ, wert_text=Anlagedatum).
  - **Gruppe C:** Krankenhausaufenthalt → `Encounter_Hospital_Stay` (eigener Store `resident_hospital_stays`;
    minimal: status=finished, class fix IMP, nur `period.end`); Empfehlung → `CarePlan_Recommendation_Receiving_Institution`
    (Store `resident_recommendations`; SNOMED 406216001 + Freitext in `activity.detail.code.text`).
  - **Gruppe D:** Mitgabe Krankenkassenkarte (Kind `boolean` + Nicht-SNOMED-CodeSystem-Support), Zuzahlungsbefreiung,
    Benachrichtigung An-/Zugehörige — alle über den generischen `StatusObservationCatalog`.
  - Bewusst NICHT gebaut (kein „built-but-unused", introspektiv als optionale Cross-Links ohne Erfassungs-Datenpunkt
    entlarvt): `Procedure_Isolation`, `Encounter_Current_Location`, `DocumentReference_ePa`.
- **Reihenfolge-Muster:** Profil introspizieren (fixe code.coding/title, value-ValueSet) → Wrapper + Leaf →
  Kandidat gegen ÜLB-IG iterieren → Sektion in `CompositionMapper::SECTIONS` + Exporter verdrahten → Gate.
- **Tooling-Hinweis:** `kbv.basis 1.3.0` erzeugt im aktuellen Validator einen bekannten Snapshot-Fehler
  (`Same id 'Observation.dataAbsentReason'`) — KBV/Validator-Inkompatibilität, nicht unsere Daten.

## Screenshots

### Bewohner-Detail (Erfassungs-Cards mit Sprung-Navigation + „→ ÜLB-Export"-Affordanz)
Jede ÜLB-relevante Erfassungs-Card trägt ein „→ ÜLB-Export"-Badge. Nach Abschluss des Vollständigkeits-
Programms reicht der Erfassungspfad über die pflegerischen Einschätzungen (Bewusstsein/Orientierung,
Kontinenz, Atmung/Atemwegszugang, Drainage mit Anlagedatum, Isolation, Patientenwunsch, Grad der
Behinderung, administrative Flags) hinaus bis zu eigenen Cards für **Krankenhausaufenthalte** und
**Empfehlungen an die aufnehmende Einrichtung**. (Screenshot zeigt den repräsentativen Card-Aufbau.)
![Bewohner-Detail](resident-show.png)

### Barthel-Index — Funktionsassessment (rendert ohne UI-Code über die generische Engine)
![Barthel-Index](barthel-assessment.png)

### Assessment-Verlauf
![Assessment-Verlauf](assessment-verlauf.png)
