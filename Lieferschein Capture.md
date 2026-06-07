# Lieferschein → Wareneingang (KI-WaWi Inkrement 1)

Foto eines Lieferscheins → VLM liest die Positionen → lokales Embedding-Artikel-Matching → bestätigter
**FIFO-Wareneingang**. „10 Gebinde Mehl geliefert" → angekommen in der Warenwirtschaft. Erstes Inkrement eines
KI-Warenwirtschafts-Programms (Regal-Zählung per Vision-MCP folgt später).

![Lieferschein-Capture](wareneingang-capture.png)

## Ablauf

1. **Foto** hochladen (Route `/wareneingang-capture`, Gate admin/buchhaltung).
2. **VLM** extrahiert Lieferant, Datum, Lieferschein-Nr. und Positionen (Text/Menge/Einheit/Einzelpreis/Charge/MHD).
3. **Artikel-Matching** je Position:
   - **Lern-Gedächtnis** (primär): normalisierter Belegtext + Lieferant → Artikel, wächst bei jeder Bestätigung.
   - **Embedding-Cosine** (sekundär): Positionstext lokal via Ollama embedden, gegen die Artikelnamen-Vektoren.
     Fehlt das Embedding-Modell → transparent übersprungen (nur Gedächtnis), nie ein gefälschter Treffer.
4. **Bestell-Abgleich**: eine eindeutige offene Bestellposition desselben Lieferanten + Artikels wird vorbelegt.
5. **Bestätigung je Position** bucht: gegen die Bestellposition (führt Liefermenge/Status nach) oder standalone
   (FIFO-Schicht mit Lieferant + Charge/MHD). Über-/Doppellieferung wirft. Artikel/Lieferant-Konsistenz wird vor
   der Buchung geprüft (kein falscher Bestand, kein vergiftetes Gedächtnis). Jede Bestätigung lernt das Gedächtnis.

## DSGVO

Berührt ausschließlich **Lieferant/Artikel/Beleg** — null Gesundheits-/Bewohnerdaten (Datenminimierung
Art. 5(1)(c)). Embeddings lokal (Ollama on-prem), mandanten-isoliert; Foto-Download signiert + tenant-scoped.

## Norm-/Architektur-Anker

Spiegelt das Beleg-Capture-Muster (VLM-Provider + Human-in-the-loop-Gate), nutzt die FIFO-Spine + Beschaffung
(`BestellungWareneingang`). Spätere Inkremente: eigenständiger Artikel-Matching-Index + Regal-Zähl-Vision-MCP
(gestripptes stockpilot als Docker-Tool wie whisper).
