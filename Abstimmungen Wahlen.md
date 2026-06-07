# Abstimmungen & Wahlen (anonym + namentlich)

Umfragen, Wahlen und Beschlüsse — geheim (anonym) oder namentlich, für Bewohner, Mitarbeitende und Gremien.
Route `/abstimmungen`.

![Abstimmungen](abstimmungen.png)

## Echte Anonymität (nicht nur Pseudonym)

Drei bewusst entkoppelte Modelle:
- **`Abstimmung`/`AbstimmungOption`** — Metadaten.
- **`Wahlteilnahme`** — personenbezogene Wählerliste, nur Boolean `hat_abgestimmt`, Unique = one-person-one-vote.
  **Timestamp-frei** (ein `updated_at` würde die Stimm-Sekunde personenbezogen lecken).
- **`Stimme`** — anonym: **UUID-PK** (keine Reihenfolge-Spur), **keine timestamps**, **kein Personen-FK** bei geheim,
  Beleg-Token (128 bit). Energiebarometer-Disziplin (kein Activity-Log).

→ Die Einzelstimme ist bei geheim für **niemanden außer der Person** rekonstruierbar (kein Personenbezug, kein
Zeitstempel, keine Sequenz, Nachbar-Tabelle timestamp-frei). DSGVO ErwG 26: echte Anonymisierung.

> **Ehrlich:** vollständige Unverkettbarkeit auch gegen Root-Admins erst mit dem Krypto-Härtungspfad
> (`GeheimKrypto`, blind-signierter Token — vorgemerkt). Beleg-Token bewusst nicht vote-beweisend.

## Rechtsrahmen

- **Geheime Wahl erzwungen** bei gesetzlichen Wahlen: **§ 5 HeimmwV** (Heimbeirat), **§ 11 MVG-EKD** (Diakonie-MAV,
  NICHT BetrVG). DS-Recht: DSG-EKD.
- **Online-Wahl** ohne Safe-Harbor → bindende Online-Wahlen hinter Inbetriebnahme-Schalter `voting.online_wahl_aktiv`
  (Default aus, blockiert schon bei der Eröffnung); Umfragen frei.

## Offen

Bewohner-Kiosk-Stimmabgabe (Residents ohne Login → Folge-Inkrement); Krypto-Härtungspfad für Server-Unverkettbarkeit.
