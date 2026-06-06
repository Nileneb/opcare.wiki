# Vision: „Ein Altenheim, eine App"

Langfristig soll **alles** rund ums Altenheim über opcare laufen — von der Pflege über Dienstplan, Personal,
Küche, Haustechnik bis zu Reports für die Geschäftsführung und dem Steuerexport ans Finanzamt.

## Leitprinzip: Bürokratie ist die Spezifikation

Deutschland hat jede Abteilung und Pflicht bis ins Detail reguliert. **Wir erfinden nichts — wir adoptieren
die Norm als Daten.** Dasselbe Muster trägt opcare schon: FHIR/ÜLB (Pflegeüberleitung), ArbZG (Dienstplan),
DAS-Pflege/QDVS (Plausibilität), Personalfragebogen (Personalakte). Jede neue Abteilung: Norm finden → als
Katalog/Regelwerk in eine Domäne gießen → rollenbasiert sichtbar machen.

## Warum das Fundament schon trägt

Bounded Contexts (`app/Domains/*`), Rollen je Mandant + Personalakte am User, Mandantentrennung,
At-Rest-Verschlüsselung, datengetriebene Regel-Engines und Standard-Adoption als CI-Gate sind **bereits
gebaut**. Eine neue Abteilung kostet damit *eine Domäne + ein paar Kataloge + Rollen-Sichtbarkeit* — kein
Re-Design.

## Abteilungs-Landkarte

| Abteilung | Norm | Status |
|---|---|---|
| Pflege + Datenaustausch | SGB XI, DNQP, FHIR/ÜLB | ✅ Kern |
| Personal & Lohn | Personalfragebogen, ArbZG, SGB IV, ELStAM | ✅ Stammakte + Dienstplan + Zeiterfassung |
| Qualitätsmanagement | DIN EN 15224, § 113 SGB XI, MD-QPR | ✅ QS-Indikatoren + QM-Norm-Checkliste |
| Hauswirtschaft/Küche | LMHV/HACCP, DIN 10506, LMIV-Allergene | ✅ Diät-/Allergen-Sicht + Speiseplan |
| Haustechnik/FM | DIN 31051, DGUV V3, TrinkwV | ✅ Mängelmeldungen + Wartungsplan |
| Soziale Betreuung | § 43b SGB XI | ✅ Angebote + Teilnahme-Nachweis je Bewohner |
| Verwaltung/Geschäftsführung | WTG, Pflegesatz § 85 SGB XI, Jahresreports | 🟡 (KPIs + QM-Checkliste) |

> **Zielstatus:** *strukturell erreicht* — jede Abteilung + Norm ist abbildbar: über die **QM-Norm-Checkliste**
> (jede Norm = ein Katalog-Eintrag, deckt alle 12 Bereiche ab) und über **operative Module** dort, wo es
> klares Outcome gibt. Neue Norm = ein Eintrag, kein Re-Design.

## Querschnitt (eine App für alles)

Arbeitszeit-Ist-Erfassung (EuGH/BAG) · interne Nachrichten/Videochat · Steuer-/Lohnexport (DEÜV/ELSTER) ·
Reparatur-Tickets · Allergen-Sicht Küche (LMIV) · Jahresreports GF — jeweils rollenbasiert.

## Roadmap (jede Stufe voll verdrahtet)

1. ✅ **DIN/QM-Checkliste** (Quality) — Nebenprodukt: die vollständige Abteilungs- + Pflichtdaten-Liste
2. ✅ Facility-Tickets (DIN 31051) · 3. ✅ Catering/Allergene (LMIV) · 4. ✅ Arbeitszeit-Ist (EuGH/BAG) ·
   5. Messaging/Video · 6. Lohn-/Steuerexport (DEÜV/ELSTER, aus eigenen Repos)

Details im Repo: `docs/vision-ein-altenheim-eine-app.md`.
