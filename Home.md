# OPCare — Projekt-Wiki

OPCare ist eine Open-Source-Pflegedokumentation für die stationäre Altenpflege (Laravel 13 / PHP 8.4 /
Livewire 4), ausgerichtet auf moderne deutsche Standards (FHIR, ÜLB-MIO, QDVS/DAS-Pflege) — ohne
Rechtsgate, solange keine Echt-Patientendaten verarbeitet werden.

Diese Wiki-Seiten halten **Doku + Screenshots** außerhalb des App-Codes — gut les- und exportierbar.
Nach Themen aufgeklappt:

## Seiten

<details open>
<summary><b>🩺 Pflege, Dokumentation & Interoperabilität</b></summary>

- **[[Track A FHIR ULB MIO]]** — Daten-Konformität: Gap-Analyse gegen den Pflegeüberleitungs-MIO, umgesetzte Phasen, Screenshots.
- **[[gematik Kostenuebersicht]]** — was je TI-Modul kostet (SMC-B, eHBA, TIaaS, KIM, ePA) und was es kostet, opcare offiziell zu machen (ISiP-Bestätigung); Einrichtung vs. Hersteller, TI-Pauschale; Auth lokal testen (Mock).
</details>

<details>
<summary><b>👥 Personal, Dienstplan & Arbeitsschutz</b></summary>

- **[[Dienstplan Arbeitsrecht]]** — Wochen-Dienstplan mit arbeitsrechtlicher Live-Prüfung (ArbZG): editierbares Regelwerk mit Gesetzeslinks + dokumentierte § 14-Begründungen für zwingende Abweichungen.
- **[[Auto Dienstplan]]** — automatischer Wochen-Dienstplan-Vorschlag aus Soll/ArbZG/Ergonomie/Wünschen; PDL prüft & gibt frei.
- **[[Tauschboerse]]** — Dienste tauschen, Krankmeldung (öffnet Vertretung) + Mindest-Fachkraftquote im Generator.
- **[[Arbeitszeiterfassung]]** — Kommen/Gehen stempeln + Wochen-Ist-vs-Soll, Team-Übersicht (BAG/EuGH).
- **[[Spitzenzeiten Spitzendienste]]** — tageszeitliche Bedarfs-Fenster (Mahlzeiten/Grundpflege) mit Soll-Personen, Wochen-Deckungsmatrix + Vorschläge für kurze Spitzendienste.
- **[[Betreuungsschluessel Schichtregeln]]** — § 113c-Personalbedarf im Dienstplan (Soll-vs-Ist-Ampel) + ergonomische Schichtregeln.
- **[[Mitarbeiterverwaltung]]** — vollständige Personalakte (Personalfragebogen, verschlüsselt) 1:1 am Benutzer, gekoppelt an Rollen + Dienstplan-Pensum.
- **[[Gefaehrdungsbeurteilung]]** — Gefährdungsbeurteilung (§ 5/§ 6 ArbSchG): GBU je Arbeitsbereich, 6 Gefährdungsfaktoren (inkl. psychischer Belastung), Risiko-Matrix, TOP-Maßnahmen + Fortschreibungs-Frist-Ampel. **Belastungs-Live-Index** je Wohnbereich (0-10-Lage-Farbverlauf) → Meldung an Leitung + Entlastungsmaßnahme; optional individuelle Selbst-Ampel hinter Mitarbeitenden-Beschluss (§ 87 BetrVG).
- **[[Arbeitsschutz Nachweise]]** — Nachweis-mit-Frist (Unterweisung/Vorsorge/Erste Hilfe/Brandschutz/BEM) mit Fälligkeits-Ampel.
- **[[Fortbildungsplan]]** — Pflicht-Themen-Matrix mit Auffrischungs-Ampel (QPR QB6): macht die Fortbildungspflicht des Trägers je Mitarbeiter:in operativ.
- **[[Energiebarometer]]** — freiwilliges, anonymes Team-Energiebarometer (§ 26 BDSG/§ 87 BetrVG): nur aktueller Wert, kein Verlauf, k-Anonymität.
- **[[Interner Chat]]** — Team-Kommunikation statt WhatsApp: 1:1/Gruppen/Stations-Kanäle/Ankündigungen, tenant-isoliert, kein Bewohner-Bezug, Ungelesen-Glocke im Header.
</details>

<details>
<summary><b>📋 Qualität, Recht & Beteiligung</b></summary>

- **[[QM-Norm-Checkliste]]** — alle Normen als datengetriebene Checkliste (QPR QB1–6 + Hygiene/DSGVO/Arbeitsschutz/Hauswirtschaft/Haustechnik/Heimrecht) mit Erfüllungsgrad + Gesetzeslinks.
- **[[Beschwerden Gewaltschutz]]** — Beschwerden/Gewaltvorfälle (§ 113 SGB XI, Landes-WTG) erfassen und an die betroffene Abteilung weiterleiten — anonym oder namentlich; Bereichsrolle wird benachrichtigt.
- **[[Gremien Heimbeirat]]** — Heimbeirat/Bewohnervertretung (HeimmwV, § 10 WBVG), Qualitätszirkel (§ 113 SGB XI) und Arbeitsschutzausschuss (§ 11 ASiG) mit Wahlperioden- und Sitzungs-Ampel.
- **[[Abstimmungen Wahlen]]** — anonyme + namentliche Abstimmungen/Wahlen (Bewohner/Mitarbeitende/Gremien); echte Anonymität (Stimme UUID/timestamp-frei), geheime Wahl erzwungen (§ 5 HeimmwV / § 11 MVG-EKD).
- **[[Vertretung Betreuungsrecht]]** — rechtliche Vertretung mit Aufgabenkreisen (§§ 1814 ff. BGB), read-only Vertreter-Portal, Pflicht-mit-Frist (§ 1863 Bericht) und Ereignis-Workflow (§ 1821).
- **[[Datenschutz VVT AVV]]** — Datenschutz-Register: Verzeichnis von Verarbeitungstätigkeiten (Art. 30 DSGVO) mit Prüf-Frist-Ampel, Auftragsverarbeitungen (Art. 28) und Art-30-Export.
- **[[FEM]]** — freiheitsentziehende Maßnahmen (§ 1831 BGB): mildere Mittel, Genehmigungs-/Befristungs-Ampel, Protokoll.
- **[[BtM Nachweis]]** — rechtssichere Betäubungsmittel-Nachweisführung (§ 13 BtMVV): bewohnerbezogen, append-only, Monatsabschluss.
- **[[Praevention]]** — kassenfinanzierte Prävention (§ 5 SGB XI) je Handlungsfeld + Verwendungsnachweis.
- **[[Skill Baum Berechtigungsmatrix]]** — Spec: wer darf was (Vorbehalt/Delegation), Skill-Baum, Beauftragten-Register.
</details>

<details>
<summary><b>🏥 Hygiene, Gebäude & Verpflegung</b></summary>

- **[[Haustechnik Instandhaltung]]** — Mängelmeldungen + Wartungsplan mit Prüffristen (DIN 31051); wiederverwendbares Ticket-Muster. Dazu **Top-Störquellen-Auswertung (6/12 Monate)** mit Notfallvorsorge je Störquelle: Mindest-Ersatzteile, fixierte Dienstleister-Reaktionszeit, Sofortmaßnahmen-Checkliste; Lücken werden rot ausgewiesen.
- **[[Brandschutz]]** — Brandschutz-Organisation (§ 10 ArbSchG / ASR A2.2/A2.3 / DIN 14096): Brandschutzordnung (Revisions-Ampel), Begehungs-Eigenkontrolle mit Mängel-Workflow + Räumungs-/Evakuierungsübung mit Frist-Ampel.
- **[[Medizinprodukte]]** — Bestandsverzeichnis + Medizinproduktebuch (MPBetreibV § 13/§ 14) mit STK/MTK-Prüffristen-Ampel, Einweisungen und Vorkommnissen (BfArM).
- **[[Trinkwasser Legionellen]]** — Legionellen-Untersuchungspflicht für Großanlagen (TrinkwV 2023 § 31): Probenahmestellen, jährliche Frist-Ampel, Maßnahmenwert 100 KbE/100 ml + § 51-Workflow (Maßnahme + Gesundheitsamt-Anzeige).
- **[[Hygiene MRE]]** — Hygieneplan (Dokument-mit-Freigabe) + MRE-/Infektions-Surveillance je Bewohner mit Meldepflicht-Verfolgung (§ 23 / §§ 6/7 IfSG).
- **[[Kueche Verpflegung]]** — die Küche sieht Allergien/Kostformen + Speiseplan mit LMIV-Allergenwarnung.
- **[[HACCP Kueche]]** — HACCP-Eigenkontrolle (VO 852/2004 Art. 5): CCP-Temperaturüberwachung (Kühlung/TK/Heißhaltung) mit Tagesblatt + Abweichungs-/Korrektur-Workflow (DIN 10508).
- **[[Reinigungsplan Kueche]]** — Reinigungs-/Desinfektionsplan (VO 852/2004 Anhang II): Aufgaben mit Intervall + Fälligkeits-Ampel + Erledigungs-Nachweis (zweite HACCP-Eigenkontroll-Säule).
- **[[Soziale Betreuung]]** — Angebote (§ 43b SGB XI) + Teilnahme-Nachweis je Bewohner.
</details>

<details>
<summary><b>📦 Warenwirtschaft, Finanzen & Dokumente</b></summary>

- **[[Buchhaltung Warenwirtschaft]]** — doppelte Buchführung (Soll/Haben) + Warenwirtschaft je Abteilung: Wareneingang/Verbrauch buchen automatisch (Lager ↔ Aufwandskonto), Unterbestand markiert.
- **[[Freie Hauptbuchung]]** — generischer Buchungssatz „Soll an Haben" direkt im Hauptbuch (GoB/PBV).
- **[[Inventur Bewertung]]** — FIFO-Vorratsbewertung (§ 256 HGB, Schichten-Ledger) + Inventur (§§ 240/241 HGB/PBV): Soll-Ist-Zählung, Differenzbuchung, eingefrorener Bestandswert.
- **[[WaWi Normen]]** — Normbereiche auf der FIFO-Spine: Charge/MHD-Rückverfolgung + Lieferanten (Art. 18 VO 178/2002), Pflegehilfsmittel (§ 40 SGB XI, nur ambulant), Gefahrstoffverzeichnis + **Betriebsanweisung** (§ 6/§ 14 GefStoffV), Beschaffung.
- **[[Budgets]]** — generische Budget-Setzungen (Hauptbuch- und Treuhand-Budgets): Monatslimit mit Warn-/Sperr-Ampel, greift beim Buchen.
- **[[Taschengeldkasse]]** — treuhänderische Barbetragsverwaltung (§ 27b SGB XII): Treuhandkonto je Bewohner, append-only Journal, monatliche Rechnungslegung.
- **[[Dokumente Dateien]]** — Bewohner-Dokumente/Fotos hochladen + protokolliert freigeben (MinIO-fähig).
</details>

<details>
<summary><b>🤖 KI-Module (lokal, DSGVO-konform)</b></summary>

- **[[VLM-Beleg-Capture]]** — Belegfoto → KI-Extraktion → Einsortierungs-Vorschlag → berechtigte Bestätigung bucht (Human-in-the-loop).
- **[[Lieferschein Capture]]** — Foto Lieferschein → VLM-Positionen → lokales Embedding-Artikel-Matching (DSGVO-lokal) → bestätigter FIFO-Wareneingang.
- **[[Datenimport]]** — Mandanten-Onboarding: CSV → editierbares Spalten-Mapping → Artikel-Matching (anlegen/mergen, Dedup) → bewerteter Anfangsbestand. Erhebt den Matching-Index zum WaWi-Fundament.
- **[[Vision Regalzaehlung]]** — Regalfoto → YOLO-Zählung (externes Vision-MCP, gestrippt aus stockpilot) → ProductLabel-Mapping → bestätigter `Inventurposition.ist_menge`. Training hinter Inbetriebnahme-Schalter.
- **[[AI-Services-Plan]]** — Ollama/whisperX als Container mit Port-Healthcheck; Orchestrierung der KI-Dienste.
</details>

<details>
<summary><b>🧭 Heimrecht, Vision & Roadmap</b></summary>

- **[[Bundesland Heimrecht]]** — föderales Heimrecht: Bundesland automatisch aus der Einrichtungs-Adresse → Landesheimgesetz (16 Länder) + Personalbemessungs-Defaults in drei Schichten (Bund → Land → Träger).
- **[[Ein Altenheim eine App]]** — Langfrist-Vision: Abteilungs-/Norm-/Daten-Landkarte + Staged Roadmap („Bürokratie ist die Spezifikation").
- **[[Norm Recherche Backlog]]** — Tiefenrecherche: Arbeitsschutz, § 113c-Betreuungsschlüssel, positive Schichtregeln, MinIO-Datei-Upload, Top-10-Audit-Lücken (Specs für den weiteren Ausbau).
- **[[Roadmap]]** — die drei Tracks (Daten / Security / TI-Anbindung) + Domäne, jetzt vs. aufgeschoben.
</details>

## Aktueller Stand (Track A — Daten-Konformität)

Das FHIR-R4-Pflegeüberleitungs-Dokument (Document-Bundle) umfasst **29 Composition-Sektionen** — neben
Diagnosen · Allergien · Medikation · Pflegeplan · Vitalwerte · Funktionsbeurteilungen (Barthel) auch
Atmung/Atemwegszugang/-unterstützung · Bewusstsein/Orientierung · Kontinenz + Harn-/Stuhlableitung (mit
Anlagedatum) · Zeitpunkt letzte Miktion/Stuhlgang · räumliche Isolation · Patientenwunsch · auffälliges
Verhalten · Grad der Behinderung · Krankenhausaufenthalt · Empfehlung an die aufnehmende Einrichtung ·
Krankenkassenkarte/Zuzahlungsbefreiung · Benachrichtigung An-/Zugehörige · Ernährung · Medizinprodukte ·
Angehörige · Verlauf.

Validiert im CI mit dem **amtlichen HL7-FHIR-Validator** gegen R4 + `de.basisprofil.r4#1.5.0` +
`kbv.mio.ueberleitungsbogen#1.0.0`: **0 errors**. Das ÜLB-MIO-Bundle (`KBV_PR_MIO_ULB_Bundle`) ist
**vollkonform** — `meta.profile` ist durchgängig geclaimt und wird **blockierend** erzwungen (expliziter
`-profile KBV_PR_MIO_ULB_Bundle`-Check, kein `continue-on-error`). Das **Vollständigkeits-Programm (Gruppen
A–D)** ist abgeschlossen: **jeder im stationären Kontext erfassbare ÜLB-Datenpunkt hat einen
UI-Erfassungspfad**. Genuin offen sind nur Sektionen ohne eigenständigen Erfassungs-Datenpunkt (siehe
Track-A-Seite).
