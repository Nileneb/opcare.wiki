# BtM-Nachweis (§ 13 BtMVV)

Rechtssichere Betäubungsmittel-Nachweisführung in der stationären Altenpflege — bewohnerbezogen, lückenlos,
unveränderbar, mit monatlichem Abschluss durch den verantwortlichen Arzt.

![BtM-Nachweis](btm-nachweis.png)

## Funktion

- **Konto je Bewohner + Substanz** (§ 5c BtMVV — kein Stationsvorrat in Pflegeheimen).
- **Append-only Bestandsbuch**: fortlaufende Nummer + fortgeschriebener Bestand je Buchung. Buchungen werden nie
  geändert — Fehler werden über eine **Korrektur**-Buchung (Bezug + Pflichtgrund) neutralisiert.
- **Vorgänge**: Lieferung (Apotheke + verschreibender Arzt), Gabe an Bewohner, **Vernichtung im Zwei-Zeugen-Prinzip**
  (BtMG § 16), Rücknahme Apotheke, Transfer bei Verlegung, Korrektur. Abgang über den Bestand hinaus wird abgelehnt.
- **Monatsabschluss** (§ 13 Abs. 2): Soll- vs. Ist-Bestand, Prüfung durch den verantwortlichen Arzt (Namenszeichen +
  Datum); bei Differenz Begründung Pflicht; danach **gesperrt** (read-only). Aufbewahrung 3 Jahre (§ 13 Abs. 3).

## Architektur

Domäne `App\Domains\Medication`: `BtmVorgang`-Enum, Modelle `BtmKonto`/`BtmBuchung`/`BtmMonatsabschluss`,
Action `BtmBuchen` (append-only, Bestandsfortschreibung in DB-Transaktion), Livewire `BtmNachweis`
(Route `/medikation/btm`, Rollen admin/pflegefachkraft). Recherche-Strang E der [[Norm Recherche Backlog]]-Umsetzung.
