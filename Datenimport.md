# WaWi-Stammdaten-Datenimport (Mandanten-Onboarding)

CSV mit Artikeln/Lieferanten/Anfangsbestand hochladen → parsen → gegen den bestehenden Katalog matchen
(anlegen vs. mergen) → **editierbare** Vorschau bestätigen → Stammdaten + bewerteter Anfangsbestand (FIFO-Schicht
+ Buchung). Danach ist ein Mandant einsatzbereit. Route `/datenimport` (Gate admin/buchhaltung).

![Datenimport](datenimport.png)

Dieses Modul erhebt den in der [[Lieferschein Capture]] gebauten **Artikel-Matching-Index** zum geteilten
WaWi-Fundament: der Import ist sein zweiter Consumer (Dedup/Merge) und macht ihn dabei besser (bestätigte Merges
lernen das Match-Gedächtnis). opcare ist System of Record; **prefilter bleibt unangetastet** — nur das
Upload→Parse→Spalten-Alias-Muster wurde geborgt, opcare-nativ und DSGVO-lokal.

## Editierbar, nicht starr

- **Spalten-Mapping** wird automatisch erkannt (viele Header-Varianten je Zielfeld) und ist manuell korrigierbar.
- Jede Zeile editierbar: Aktion (anlegen/mergen/überspringen), Match-Kandidat, Menge/Einstandspreis.
- **Nichts wird ohne Bestätigung gebucht** (Human-in-the-loop). Zeilenweise oder „Alle übernehmen".
- Beim Mergen werden **nur leere Felder ergänzt** — kein Blind-Overwrite bestehender Stammdaten.

## Anfangsbestand (umschaltbar)

- **Eröffnungsbilanz (EBK)** — Standard: *Warenbestand an Konto 9000 „Anfangsbestand"* (Passiv), sauber beim
  Go-live, keine Scheinschuld.
- **Echte Verbindlichkeit**: *Warenbestand an Verbindlichkeiten* — falls der Anfangsbestand eine reale offene
  Lieferung ist.

In beiden Fällen entsteht die FIFO-Bewertungsschicht.

## DSGVO

Nur Artikel/Lieferant/Bestand — **null Personendaten**. Upload-Datei tenant-scoped + signiert; die UI warnt vor
bewohnerbezogenen Inhalten.
