# VLM-Beleg-Capture

Belegfoto hochladen → ein vision-fähiges Ollama-Modell liest die Daten aus → opcare schlägt eine Buchung vor →
**erst nach menschlicher Bestätigung** wird gebucht. Die KI-Ausgabe ist nie bindend.

![Beleg-Capture (VLM)](belegerfassung.png)

## Foto → Vorschlag → berechtigte Bestätigung

Das Originalbild wird als Media (MinIO-fähig) gespeichert (Audit-Spur). Das VLM extrahiert Belegtyp, Datum, Betrag,
Lieferant und Positionen über einen **strengen Prompt** („erfinde keine Fakten" — fehlende Angaben bleiben leer);
das Roh-JSON bleibt zur Nachvollziehbarkeit erhalten. Daraus wird ein **Einsortierungs-Vorschlag** mit Ziel-Slot:
mit Betrag → Buchhaltungs-Buchung (buchbar), sonst „unklar" (kein geratenes Ziel).

Ein:e Berechtigte:r bestätigt oder verwirft. Erst die Bestätigung **schreibt** den Zieldatensatz — für einen
Buchhaltungs-Beleg eine Buchung über dieselbe Buchungs-Action wie die [[Freie Hauptbuchung]] (Betrag/Datum
vorbelegt, Konten wählt der Mensch). So kann eine KI-Halluzination nichts still anlegen.

## Berechtigung

Der Schreibvorgang ist eine **Finanzbuchung** → rollen-gegated (admin/buchhaltung), konsistent mit der
[[Buchhaltung Warenwirtschaft]]. Analysieren/Vorschläge-Sehen ebenfalls (Belegdaten).

## Dev/Test ohne GPU

`SPEECH_FAKE=true` bindet einen deterministischen Fake-Analyzer — die ganze Pipeline ist ohne GPU test- und
demobar. Das echte VLM-Modell läuft lokal über die [[AI-Services-Plan]] (`scripts/ai-services.sh`).

## Datenmodell

Domäne `Capture`: `BelegAnalyse` (HasMedia, Roh-JSON, Konfidenz) + `EinsortierungsVorschlag` (Ziel-Typ/-Felder,
Status, verknüpfte Buchung). Norm-/Plan-Bezug: *docs/vlm-beleg-capture.md*, AI-Services-Plan §2.
