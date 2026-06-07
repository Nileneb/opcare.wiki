# Vision-Regalzählung (YOLO über Vision-MCP)

Ein Regalfoto wird per YOLO gezählt, die Zahl auf den Artikel-Katalog gemappt und nach Bestätigung als
**`Inventurposition.ist_menge`** in eine offene Inventur gebucht. Route `/regalzaehlung`
(Gate admin/buchhaltung/pflegefachkraft).

![Regalzählung](regalzaehlung.png)

**opcare bleibt System of Record.** Die Optik läuft im eigenen, zustandsarmen **Vision-MCP**
([Nileneb/vision-mcp](https://github.com/Nileneb/vision-mcp)) — gestrippt aus stockpilot, verpackt wie whisperX-mcp
(MCP über HTTP + Docker, GPU-CDI, `scripts/ai-services.sh`). Das MCP hält nur die `.pt`-Gewichte je Mandant.

## Der Loop (Human-in-the-loop)

1. **Labeling** — Foto → MCP-`auto_annotate` (YOLO11x + SAM2) schlägt Boxen vor; Mensch bestätigt → Datensatz.
2. **Training** — `train` (async Job) → neues aktives `YoloModell`. **Hinter Inbetriebnahme-Schalter**
   (`vision.training_aktiv`, default aus; Dataset-/ZIP-Pipeline ist Folge-Inkrement).
3. **Zählen** — Foto → MCP-`detect(model_path)` → Detektionen → über `ProductLabel` (yolo-Label → Artikel ×
   Multiplier, „1 Kiste = 12") → Mengenvorschlag je Artikel.
4. **Buchen** — berechtigte Person bestätigt die editierbare Menge → `Inventurposition.ist_menge` in eine **offene**
   Inventur. Fehlt der Artikel in der Inventur → Fehler (kein stilles Anlegen). **Der Outcome-Anker.**

## Sicherheit / DSGVO

Vision-MCP: Bearer-Token auf `/mcp*`, Path-Traversal-Schutz auf `model_path`, Zip-Slip-Schutz + `tenant_id`-Whitelist
beim Training. opcare: tenant-scoped Buchung, signierte Foto-Downloads. **Null Personendaten** — nur Regalfotos/
Artikel/Label; die UI warnt vor Bewohner-/Mitarbeiterbildern (Art. 9 DSGVO).

## Reife

Ohne trainiertes Modell liefert `detect` nur Basis-COCO-Klassen → die Zähl-Buchung ist erst nach Training je Mandant
sinnvoll. Bis dahin „gebaut & nutzbar für Labeling"; Training + scharfe Buchung pro Mandant frei schaltbar
(`docs/INBETRIEBNAHME.md`).
