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
> (`GeheimKrypto`, blind-signierter Token). Beleg-Token bewusst nicht vote-beweisend.

### `GeheimKrypto` — gebaut & stillgelegt (echter Schalter)

Der krypto-unverkettbare Modus ist kein loses Versprechen mehr, sondern ein **registrierter Inbetriebnahme-Schalter**
`voting.krypto_unverkettbarkeit_aktiv` (Default aus): Enum-Case `Stimmodus::GeheimKrypto`, Service-Sperre an der
Quelle (Anlegen **und** Stimmabgabe lehnen ab) und UI-Ausblendung greifen bereits. **Stillgelegt, weil die
Krypto-Primitive (blind-signierter Token) selbst noch nicht implementiert ist** — bis dahin lehnt der Code den Modus
ab, statt eine Root-Unverkettbarkeit vorzutäuschen. Aktivieren = Token-Fluss bauen, dann Schalter umlegen.

## Rechtsrahmen

- **Geheime Wahl erzwungen** bei gesetzlichen Wahlen: **§ 5 HeimmwV** (Heimbeirat), **§ 11 MVG-EKD** (Diakonie-MAV,
  NICHT BetrVG). DS-Recht: DSG-EKD.
- **Online-Wahl** ohne Safe-Harbor → bindende Online-Wahlen hinter Inbetriebnahme-Schalter `voting.online_wahl_aktiv`
  (Default aus, blockiert schon bei der Eröffnung); Umfragen frei.

## Offen

Bewohner-Kiosk-Stimmabgabe (Residents ohne Login → Folge-Inkrement); Implementierung der Krypto-Primitive für den
bereits als Schalter gebauten `GeheimKrypto`-Modus (siehe oben).
