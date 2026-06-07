# Inventur & FIFO-Bestandsbewertung

Die Warenwirtschaft bewertet ihre Vorräte nach **FIFO** (Verbrauchsfolge, § 256 HGB) und führt eine
**Inventur** (§§ 240/241 HGB i. V. m. PBV) — das Fundament für den weiteren WaWi-Ausbau.

![Inventur](inventur.png)

## FIFO-Schichten

Jeder Wareneingang legt eine **Lagerschicht** (Lot) mit ihrem Einstandspreis an. Der Verbrauch zehrt die
ältesten Schichten zuerst ab und bucht die **tatsächlichen Schichtkosten** (kein Mischpreis); je angezehrter
Schicht entsteht ein unveränderlicher **Schichtabgang** — zugleich die Brücke für den späteren
bewohnerbezogenen Verbrauch (§ 40 SGB XI) und die Chargen-Rückverfolgung (Art. 18 VO 178/2002). Reicht der
Bestand nicht, wird die Buchung abgewiesen (kein stilles Klemmen). Der **Bestandswert** je Artikel ist
`Σ Restmenge × Einstandspreis` und erscheint in der [[Buchhaltung Warenwirtschaft|Buchhaltung]].

## Inventur-Workflow

1. **Starten** — Stichtag, optional je Abteilung; Soll-Mengen werden gesnapshottet.
2. **Zählen** — Ist-Menge je Artikel erfassen.
3. **Abschließen** — Differenzen werden gebucht (Schwund FIFO ab gegen *Inventurdifferenz/Warenbestand*,
   Mehrbestand als neue Schicht), der Bestand auf das Ist abgeglichen und der **Bestandswert eingefroren**.

Nicht gezählte Positionen werden **nicht** als 0-Differenz gefälscht, sondern transparent als „nicht
gezählt" ausgewiesen.

## Norm-Anker

- **§ 256 HGB** — FIFO als zulässige Bewertungsvereinfachung (Verbrauchsfolge).
- **§§ 240/241 HGB** — Inventar/Inventur (inkl. permanenter Inventur auf Basis der Lagerfortschreibung).
- **PBV** verweist für die Inventur auf §§ 240/241 HGB.

Norm-/Code-Bezug: *docs/inventur-bewertung.md*.
