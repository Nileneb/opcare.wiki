# Buchhaltung & Warenwirtschaft

„Eine App fürs ganze Heim" hört nicht bei der Pflege auf: die Verwaltung braucht eine **doppelte
Buchführung** (HGB §§ 238 ff., Pflege-Buchführungsverordnung) — und der Materialfluss der Abteilungen
soll automatisch dort landen, statt von Hand nachgebucht zu werden.

![Buchhaltung & Warenwirtschaft](buchhaltung.png)

## Funktion

- **Kontensalden** — Standard-Kontenrahmen je Einrichtung (Kasse, Bank, Verbindlichkeiten, Warenbestand
  + je Abteilung ein Aufwandskonto). Der Saldo rechnet je Kontoart richtig herum (Aktiv/Aufwand: Soll−Haben;
  Passiv/Ertrag: Haben−Soll).
- **Lagerartikel** — je Abteilung (Küche, Pflege, Haustechnik …), mit Bestand, Mindestbestand und
  EK-Preis. **Unterbestand** wird rot markiert.
- **Wareneingang / Verbrauch** — die beiden operativen Aktionen buchen automatisch (s. u.) und führen den
  Lagerbestand. Jede Bewegung ist mit ihrer Buchung verknüpft.
- **Journal** — die letzten Buchungen (Datum · Soll · Haben · Text · Betrag).

## Die Verknüpfung (der eigentliche Punkt)

```
Wareneingang  (Menge × EK-Preis):   Soll 3980 Warenbestand        an  Haben 1600 Verbindlichkeiten
Verbrauch     (Menge × EK-Preis):   Soll 54xx Abteilungs-Aufwand  an  Haben 3980 Warenbestand
```

So schlägt jeder Einkauf und jeder Materialverbrauch einer Abteilung **ohne manuelle Nachbuchung** in der
Finanzbuchhaltung durch — die Warenwirtschaft der anderen Abteilungen ist mit der Buchhaltung verdrahtet.

## Rollenbasiert

Route `/buchhaltung`, sichtbar für `admin` + die neue Rolle `buchhaltung` (sonst 403). Mandantengetrennt
über den Tenant-Scope; der Kontenrahmen wird je Einrichtung idempotent angelegt.

## Architektur

Domäne `App\Domains\Accounting`: `KontoTyp`/`Abteilung`-Enums, Modelle `Konto`/`Buchung`/`Artikel`/
`Lagerbewegung`, Aktionen `Buchen`/`Wareneingang`/`Warenverbrauch` (alle in DB-Transaktion) und
`AccountingDefaults` (Standard-Kontenrahmen). Teil der Vision [[Ein Altenheim eine App]] (Stufe 7).
