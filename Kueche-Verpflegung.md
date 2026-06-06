# Küche & Verpflegung (LMIV)

„Die Küche kann sehen, wer Allergien hat." Genau das — und mehr: die Küche zieht ihre Information aus den
**vorhandenen Pflegedaten** (kein Doppelt-Erfassen) und kennzeichnet den Speiseplan nach **LMIV**
(VO (EU) Nr. 1169/2011, die 14 kennzeichnungspflichtigen Allergene).

![Küche & Verpflegung](kueche.png)

## Funktion

- **Diäten & Lebensmittelallergien** — je Bewohner die **Nahrungsmittelallergien** (aus `ResidentAllergy`,
  Kategorie „Nahrung") + **Kostform/Ernährungsform** (aus den pflegerischen Einschätzungen). Reine Anzeige
  aus Bestandsdaten → sofort befüllt, kein totes Feature.
- **Speiseplan** je Tag/Mahlzeit mit **Allergenkennzeichnung** (14 LMIV-Allergene als Tags).
- **Allergen-Warnung** — je Gericht werden **betroffene Bewohner** ausgewiesen: ein unscharfer Abgleich der
  Gericht-Allergene gegen die Allergie-Freitexte (Hinweis, keine Garantie). Im Screenshot: „Erdnuss-Hähnchen"
  → „⚠ Betrifft: Maria Schneider — Erdnüsse".

## Rollenbasiert

Die Küche zeigt Gesundheitsdaten → Zugriff für `kueche` + Pflege-/Leitungsrollen (Mandantentrennung +
Policy). Neue Rolle `kueche`.

## Architektur

Domäne `App\Domains\Catering`: `LmivAllergen`-Enum (14 EU-Allergene mit Match-Keywords), `Mahlzeit`-Enum,
`Gericht` (Speiseplan) + `CateringService` (Diät-Aggregation + Allergen-Match). Teil der Vision
[[Ein Altenheim eine App]] (Stufe 3). Macht den QM-Checklisten-Punkt LMIV (`hw_allergene`) operativ.
