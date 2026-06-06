# Freie Hauptbuchung

Die Buchhaltung konnte bisher nur Wareneingang/-verbrauch automatisch buchen. Für generische Geschäftsvorfälle
(Einzahlung, Zahlung, Korrektur, Spende) gibt es jetzt eine **freie Buchungsmaske** im Hauptbuch — über dieselbe
zentrale Buchungs-Action, die schon die Warenwirtschaft nutzt.

![Buchhaltung mit freier Buchung](buchhaltung.png)

## Buchungssatz „Soll an Haben"

Soll-Konto, Haben-Konto, Betrag, Datum, Buchungstext und optionaler Beleg ergeben einen Buchungssatz im Journal
(GoB / [PBV](https://www.gesetze-im-internet.de/pbv/)). Soll- und Haben-Konto müssen verschieden sein, der Betrag
positiv; beide Konten sind tenant-geprüft (kein IDOR). Die Salden aktualisieren sich nach Kontoart wie bei jeder
Buchung. Sichtbar für die Finanzrollen (admin/buchhaltung).

## Datenmodell

Keine neue Tabelle — schreibt über die vorhandene `Buchen`-Action in `buchungen`. Siehe
[[Buchhaltung Warenwirtschaft]]. Norm-Mapping: *docs/freie-hauptbuchung.md*.
