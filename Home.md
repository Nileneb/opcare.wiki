# OPCare — Projekt-Wiki

OPCare ist eine Open-Source-Pflegedokumentation für die stationäre Altenpflege (Laravel 13 / PHP 8.4 /
Livewire 4), ausgerichtet auf moderne deutsche Standards (FHIR, ÜLB-MIO, QDVS/DAS-Pflege) — ohne
Rechtsgate, solange keine Echt-Patientendaten verarbeitet werden.

Diese Wiki-Seiten halten **Doku + Screenshots** außerhalb des App-Codes — gut les- und exportierbar.

## Seiten

- **[[gematik Kostenuebersicht]]** — was je TI-Modul kostet (SMC-B, eHBA, TIaaS, KIM, ePA) und was es kostet,
  opcare offiziell zu machen (ISiP-Bestätigung); Einrichtung vs. Hersteller, TI-Pauschale, DiPA irrelevant.
- **[[Track A FHIR ULB MIO]]** — Daten-Konformität: Gap-Analyse gegen den Pflegeüberleitungs-MIO,
  umgesetzte Phasen, Screenshots der Oberfläche.
- **[[Dienstplan Arbeitsrecht]]** — Wochen-Dienstplan mit arbeitsrechtlicher Live-Prüfung (ArbZG):
  editierbares Regelwerk mit Gesetzeslinks + dokumentierte § 14-Begründungen für zwingende Abweichungen.
- **[[Mitarbeiterverwaltung]]** — vollständige Personalakte (Personalfragebogen, verschlüsselt) 1:1 am
  Benutzer, gekoppelt an Rollen + Dienstplan-Pensum.
- **[[Arbeitszeiterfassung]]** — Kommen/Gehen stempeln + Wochen-Ist-vs-Soll, Team-Übersicht (BAG/EuGH).
- **[[QM-Norm-Checkliste]]** — alle Normen als datengetriebene Checkliste (QPR QB1–6 + Hygiene/DSGVO/
  Arbeitsschutz/Hauswirtschaft/Haustechnik/Heimrecht) mit Erfüllungsgrad + Gesetzeslinks.
- **[[Haustechnik Instandhaltung]]** — Mängelmeldungen + Wartungsplan mit Prüffristen (DIN 31051);
  erste Vision-Stufe über die Pflege hinaus, wiederverwendbares Ticket-Muster.
- **[[Medizinprodukte]]** — Bestandsverzeichnis + Medizinproduktebuch (MPBetreibV § 13/§ 14) mit
  STK/MTK-Prüffristen-Ampel, Einweisungen und Vorkommnissen (BfArM).
- **[[Beschwerden Gewaltschutz]]** — Beschwerden/Gewaltvorfälle (§ 113 SGB XI, Landes-WTG) erfassen und an die
  betroffene Abteilung weiterleiten — anonym oder namentlich, je nach Wahl des Melders; Bereichsrolle wird benachrichtigt.
- **[[Gremien Heimbeirat]]** — Heimbeirat/Bewohnervertretung (HeimmwV, § 10 WBVG), Qualitätszirkel (§ 113 SGB XI)
  und Arbeitsschutzausschuss (§ 11 ASiG) mit Wahlperioden- und Sitzungs-Ampel.
- **[[Vertretung Betreuungsrecht]]** — rechtliche Vertretung mit Aufgabenkreisen (§§ 1814 ff. BGB), read-only
  Vertreter-Portal, Pflicht-mit-Frist (§ 1863 Bericht) und Ereignis-Workflow (§ 1821: MD-Begutachtung,
  Heilbehandlung, Krankenhaus, Heimvertrag, Briefwahl → aufgabenkreis-gefilterte Benachrichtigung).
- **[[Datenschutz VVT AVV]]** — Datenschutz-Register: Verzeichnis von Verarbeitungstätigkeiten (Art. 30 DSGVO)
  mit Prüf-Frist-Ampel, Auftragsverarbeitungen (Art. 28) und vorlagefähigem Art-30-Export.
- **[[Hygiene MRE]]** — Hygieneplan (Dokument-mit-Freigabe) + MRE-/Infektions-Surveillance je Bewohner mit
  Meldepflicht-Verfolgung (§ 23 / §§ 6/7 IfSG).
- **[[Fortbildungsplan]]** — Pflicht-Themen-Matrix mit Auffrischungs-Ampel (QPR QB6): macht die
  Fortbildungspflicht des Trägers je Mitarbeiter:in operativ.
- **[[Bundesland Heimrecht]]** — föderales Heimrecht: Bundesland automatisch aus der Einrichtungs-Adresse →
  Landesheimgesetz (16 Länder) + Personalbemessungs-Defaults in drei Schichten (Bund → Land → Träger).
- **[[Energiebarometer]]** — freiwilliges, anonymes Team-Energiebarometer (§ 26 BDSG/§ 87 BetrVG): nur aktueller
  Wert, kein Verlauf, anonymer Hausschnitt mit k-Anonymität.
- **[[Freie Hauptbuchung]]** — generischer Buchungssatz „Soll an Haben" direkt im Hauptbuch (GoB/PBV).
- **[[VLM-Beleg-Capture]]** — Belegfoto → KI-Extraktion → Einsortierungs-Vorschlag → berechtigte Bestätigung bucht
  (Human-in-the-loop, kein stiller Schreibvorgang).
- **[[Spitzenzeiten Spitzendienste]]** — tageszeitliche Bedarfs-Fenster (Mahlzeiten/Grundpflege) mit Soll-Personen,
  Wochen-Deckungsmatrix gegen die geplanten Schichten + Vorschläge für kurze Spitzendienste.
- **[[Kueche Verpflegung]]** — die Küche sieht Allergien/Kostformen + Speiseplan mit LMIV-Allergenwarnung.
- **[[Soziale Betreuung]]** — Angebote (§ 43b SGB XI) + Teilnahme-Nachweis je Bewohner.
- **[[Buchhaltung Warenwirtschaft]]** — doppelte Buchführung (Soll/Haben) + Warenwirtschaft je Abteilung:
  Wareneingang/Verbrauch buchen automatisch (Lager ↔ Aufwandskonto), Unterbestand markiert.
- **[[Budgets]]** — generische Budget-Setzungen (ein Muster für Hauptbuch- und Treuhand-Budgets): Monatslimit mit
  Warn-/Sperr-Ampel, greift beim Buchen.
- **[[Inventur Bewertung]]** — FIFO-Vorratsbewertung (§ 256 HGB, Schichten-Ledger) + Inventur (§§ 240/241 HGB/PBV):
  Soll-Ist-Zählung, Differenzbuchung, eingefrorener Bestandswert.
- **[[WaWi Normen]]** — vier Normbereiche auf der FIFO-Spine: Charge/MHD-Rückverfolgung + Lieferanten
  (Art. 18 VO 178/2002), Pflegehilfsmittel-Verbrauch (§ 40 SGB XI, ehrlich: nur ambulant), Gefahrstoffverzeichnis
  (§ 6 GefStoffV, GHS/SDB), Beschaffung/Bestellwesen (Wareneingang gegen Bestellung).
- **[[Lieferschein Capture]]** — KI-WaWi: Foto Lieferschein → VLM-Positionen → lokales Embedding-Artikel-Matching
  (DSGVO-lokal) → bestätigter FIFO-Wareneingang (standalone/gegen Bestellung).
- **[[Datenimport]]** — Mandanten-Onboarding: CSV → editierbares Spalten-Mapping → Artikel-Matching (anlegen/mergen,
  Dedup) → bewerteter Anfangsbestand (FIFO, EBK/Verbindlichkeit). Erhebt den Matching-Index zum WaWi-Fundament.
- **[[Vision Regalzaehlung]]** — Regalfoto → YOLO-Zählung (externes Vision-MCP, gestrippt aus stockpilot) →
  ProductLabel-Mapping → bestätigter `Inventurposition.ist_menge`. Labeling/Training hinter Inbetriebnahme-Schalter.
- **[[Abstimmungen Wahlen]]** — anonyme + namentliche Abstimmungen/Wahlen (Bewohner/Mitarbeitende/Gremien); echte
  Anonymität (Stimme UUID/timestamp-frei), geheime Wahl erzwungen (§ 5 HeimmwV / § 11 MVG-EKD).
- **[[Taschengeldkasse]]** — treuhänderische Barbetragsverwaltung (§ 27b SGB XII): Treuhandkonto je Bewohner,
  append-only Journal, Budget-Setzungen mit Warn-/Sperr-Ampel, monatliche Rechnungslegung.
- **[[Dokumente Dateien]]** — Bewohner-Dokumente/Fotos hochladen + protokolliert freigeben (MinIO-fähig).
- **[[Betreuungsschluessel Schichtregeln]]** — §113c-Personalbedarf im Dienstplan (Soll-vs-Ist-Ampel) + ergonomische Schichtregeln.
- **[[Arbeitsschutz Nachweise]]** — Nachweis-mit-Frist (Unterweisung/Vorsorge/Erste Hilfe/Brandschutz/BEM) mit Fälligkeits-Ampel.
- **[[Auto Dienstplan]]** — automatischer Wochen-Dienstplan-Vorschlag aus Soll/ArbZG/Ergonomie/Wünschen; PDL prüft & gibt frei.
- **[[Tauschboerse]]** — Dienste tauschen, Krankmeldung (öffnet Vertretung) + Mindest-Fachkraftquote im Generator.
- **[[Praevention]]** — kassenfinanzierte Prävention (§5 SGB XI) je Handlungsfeld + Verwendungsnachweis.
- **[[BtM Nachweis]]** — rechtssichere Betäubungsmittel-Nachweisführung (§13 BtMVV): bewohnerbezogen, append-only, Monatsabschluss.
- **[[FEM]]** — freiheitsentziehende Maßnahmen (§1831 BGB): mildere Mittel, Genehmigungs-/Befristungs-Ampel, Protokoll.
- **[[Ein Altenheim eine App]]** — Langfrist-Vision: Abteilungs-/Norm-/Daten-Landkarte + Staged Roadmap
  („Bürokratie ist die Spezifikation").
- **[[Norm Recherche Backlog]]** — Tiefenrecherche 2026-06: Arbeitsschutz, §113c-Betreuungsschlüssel,
- **[[Skill Baum Berechtigungsmatrix]]** — Spec: wer darf was (Vorbehalt/Delegation), Skill-Baum, Beauftragten-Register.
  positive Schichtregeln, MinIO-Datei-Upload, Top-10-Audit-Lücken (Specs für den weiteren Ausbau).
- **[[AI-Services-Plan]]** — geplant: Ollama/whisperX als Container mit Port-Healthcheck, VLM-Beleg-Capture
  (Foto→Vorschlag→berechtigte Bestätigung), Budget-Setzungen für die Taschengeldkasse.
- **[[Roadmap]]** — die drei Tracks (Daten / Security / TI-Anbindung) + Domäne, jetzt vs. aufgeschoben.

## Aktueller Stand (Track A — Daten-Konformität)

Das FHIR-R4-Pflegeüberleitungs-Dokument (Document-Bundle) umfasst **13 Composition-Sektionen**:
Diagnosen · Allergien · Medikation · Pflegeplan · Vitalwerte · Funktionsbeurteilungen (Barthel) ·
Atmung · Bewusstsein/Orientierung · Kontinenz · Ernährung · Medizinprodukte · Angehörige · Verlauf.

Validiert im CI mit dem **amtlichen HL7-FHIR-Validator** gegen R4 + `de.basisprofil.r4#1.5.0`: **0 errors**.
ÜLB-MIO-Vollkonformität (`meta.profile`) wird in Phase 6 schrittweise erreicht (siehe Track-A-Seite).
