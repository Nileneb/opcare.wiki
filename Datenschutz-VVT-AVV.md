# Datenschutz-Register (Art. 30/28 DSGVO)

Datenschutz ist in der Pflege keine Kür: es werden durchgehend **Gesundheitsdaten** (besondere Kategorie nach
Art. 9 DSGVO / § 22 BDSG) verarbeitet. OPCare führt die beiden zentralen DSGVO-Nachweise als **editierbaren
Katalog mit Ampel** — dieselbe Idee wie die [[QM-Norm-Checkliste]].

![Datenschutz-Register](datenschutz.png)

## Verzeichnis von Verarbeitungstätigkeiten (Art. 30)

Jede Verarbeitung trägt die Pflichtangaben: Zweck, **Rechtsgrundlage** (Art. 6 lit. a–f bzw. Art. 9 für
Gesundheitsdaten), Kategorien Betroffener und Daten, Empfänger, Drittlandtransfer, Löschfrist und einen
TOM-Verweis. Aus Prüfdatum + Intervall ergibt sich die **Aktualitäts-Ampel** (ungeprüft/überfällig rot, bald
fällig gelb). Ein Standard-Verzeichnis für eine Pflegeeinrichtung ist vorbefüllt (Pflegedokumentation,
Medikation/BtM, Abrechnung, Personalverwaltung, Belegung/Vertretung, Hygiene-Surveillance, optional
Videoüberwachung) und je Einrichtung editierbar.

## Auftragsverarbeitungen (Art. 28)

Dienstleister, die personenbezogene Daten im Auftrag verarbeiten (Hosting, Abrechnung, TI-Anbieter), brauchen
einen **schriftlichen AV-Vertrag**. OPCare führt sie als eigenes Register; fehlt das Vertragsdatum, ist der
Eintrag **rot** (kein AVV nachgewiesen). Optional ist jede Auftragsverarbeitung mit einer Verarbeitungstätigkeit
verknüpft.

## Art-30-Export

Ein Klick erzeugt das **vorlagefähige Verzeichnis** als Textdatei (Verantwortlicher, alle Art-30-Felder je
Verarbeitung, anschließend die Art-28-Dienstleister) — vorlegbar gegenüber der Aufsichtsbehörde.

## Datenmodell

`Verarbeitungstaetigkeit` und `Auftragsverarbeitung` (Domain `Compliance`), tenant-gescopt, nur für die Leitung.
Die/der Datenschutzbeauftragte (Art. 37 DSGVO) ist im [[Beauftragten-Register|Skill Baum Berechtigungsmatrix]]
hinterlegt, die TOM im Sicherheitskonzept. Recherche + Norm-Mapping: *docs/datenschutz-vvt-avv.md*.
