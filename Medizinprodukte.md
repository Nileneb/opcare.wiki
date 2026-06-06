# Medizinprodukte: Bestandsverzeichnis & Medizinproduktebuch (MPBetreibV)

Verwaltung aller aktiven, nichtimplantierbaren Medizinprodukte der Einrichtung: **Bestandsverzeichnis (§ 14)**,
**Medizinproduktebuch (§ 13)** mit **STK/MTK-Prüffristen-Ampel** (§ 12/§ 15), dokumentierten **Einweisungen**
(§ 4/§ 11) und **Funktionsstörungen/Vorkommnissen** (§ 13, BfArM-Meldung). Schließt die Audit-Lücke
„Medizinprodukte" und ist der Top-Kandidat der Gesetzes-Recherche (§ 2).

![Medizinprodukte](medizinprodukte.png)

## Rechtsgrundlagen (per Legal Data Hunter belegt)

- **MPBetreibV 2025** — gilt nach § 2 Abs. 4 ausdrücklich auch für Pflegeeinrichtungen.
  - **§ 14 Bestandsverzeichnis** für alle aktiven nichtimplantierbaren Produkte: Bezeichnung/Art/Typ,
    Los-/Seriennummer, Anschaffungsjahr, Hersteller/Bevollmächtigter, betriebl. Identifikationsnummer,
    Standort + betriebliche Zuordnung.
  - **§ 13 Medizinproduktebuch** für Anlage-1/2-Produkte: Einweisung, eingewiesene Personen, STK/MTK-Fristen,
    Funktionsstörungen, Vorkommnismeldungen. Aufbewahrung **5 Jahre** nach Außerbetriebnahme.
  - **§ 4/§ 11 Einweisung** — nur eingewiesene Personen dürfen das Produkt benutzen; dokumentationspflichtig.
  - **§ 12 STK** (Anlage 1, ≤ 2 Jahre) / **§ 15 MTK** (Anlage-2-Fristen) → Frist-Ampel.
  - **§ 6 MPSB** (Beauftragte:r für Medizinproduktesicherheit, ab > 20 Beschäftigten) — im
    Beauftragten-Register als Rolle `mp_sicherheit` enthalten.
  - **§ 19** — Verstöße sind Ordnungswidrigkeiten.
- **§ 3 MPAMIV** — Meldepflicht schwerwiegender Vorkommnisse an das **BfArM**.

## Bedienung

- **Bestandsverzeichnis** als Liste mit Prüf-Ampel (grau = keine Anlagen-Pflicht, grün/amber/rot je STK/MTK);
  Klick wählt ein Produkt.
- **Aufnehmen**: § 14-Stammdaten; bei Anlage 1 wird das STK-Standardintervall (24 Monate) vorbelegt.
- **Detail**: Stammdaten, Prüffristen (STK/MTK dokumentieren), eingewiesene Personen, Vorkommnisse (behoben /
  BfArM-Meldung quittieren), Außer-/Wieder-Inbetriebnahme.
- **Berechtigung**: Verwalten dürfen Leitung/Pflegefachkraft/Haustechnik (sonst nur Ansicht); jede schreibende
  Aktion ist server-seitig abgesichert, alle Änderungen revisionssicher protokolliert, strikt mandantengetrennt.

## Datenmodell (`app/Domains/Facility`)

| Tabelle | Zweck |
| --- | --- |
| `medizinprodukte` | Bestandsverzeichnis § 14 + Stammdaten Medizinproduktebuch § 13 (Anlage, STK/MTK-Fristen) |
| `medizinprodukt_einweisungen` | eingewiesene Personen (§ 4/§ 11) |
| `medizinprodukt_vorkommnisse` | Funktionsstörungen/Vorkommnisse (§ 13, BfArM) |

`MpAnlage` (keine/anlage1/anlage2) treibt Buch-, STK- und MTK-Pflicht; `Medizinprodukt::pruefAmpel()` liefert
den schlechtesten Prüfstatus (Nachweis-mit-Frist-Muster wie [[Haustechnik Instandhaltung]] / Beauftragten-Register).

Siehe auch: [[Haustechnik Instandhaltung]], Beauftragten-Register, [[Taschengeldkasse]].
