# Vertretung & Betreuungsrecht (§§ 1814 ff. BGB)

Rechtliche Vertretungen (Betreuer:innen, Bevollmächtigte) sind keine Stammdaten-Fußnote: das reformierte
Betreuungsrecht gibt ihnen **konkrete Rechte und Pflichten**. OPCare bildet diese als **App-Logik** ab, damit der
Träger seine Informations-/Beteiligungspflichten *ohne Mehraufwand* korrekt erfüllt.

![Vertretungen & Stakeholder](vertretungen.png)

## Aufgabenkreise statt Pauschal-Vollmacht (§ 1815 BGB)

Eine Betreuung gilt **nur für die gerichtlich angeordneten Aufgabenkreise**. OPCare führt sie als Set:
Gesundheitssorge, Aufenthaltsbestimmung, Vermögenssorge, Wohnungsangelegenheiten, Behördenangelegenheiten,
Postangelegenheiten. **Jede Sicht und jede Benachrichtigung der Vertretung wird über die Aufgabenkreise gegated**
— dieselbe Idee wie die `Befugnis` beim Personal.

## Ereignis-Workflow — Rechte wahren (§ 1821 BGB)

Bei wesentlichen Ereignissen hat die Vertretung ein Recht auf Beteiligung oder zumindest Information. Die Leitung
meldet das Ereignis; OPCare benachrichtigt **genau die nach Aufgabenkreis berechtigten** Vertretungen und
dokumentiert die Pflichterfüllung (`informiert_am`).

| Ereignis | benachrichtigte Aufgabenkreise | Recht |
|---|---|---|
| MD-Begutachtung (Pflegegrad) | Gesundheits-/Aufenthaltssorge | § 18 SGB XI, § 1821 BGB |
| Heilbehandlung — Einwilligung | Gesundheitssorge | § 1827 BGB |
| Ärztliche Maßnahme / FEM | Gesundheitssorge | §§ 1829/1831/1832 BGB |
| Krankenhaus-Verlegung / Notfall | Gesundheits-/Aufenthaltssorge | § 1821 BGB |
| Heimvertrag / Entgelt / Wohnung | Wohnungs-/Vermögenssorge | §§ 1833/1835 BGB, WBVG |
| Posteingang (Behörde, **Briefwahl**) | Postangelegenheiten | § 1815 Abs. 2 Nr. 4 BGB |
| Sterbefall | alle aktiven Vertretungen | § 1821 BGB |

Hat die Vertretung ein Nutzerkonto, läuft die Benachrichtigung in-app über die Glocke ([[Mitarbeiterverwaltung]]
Notification-Kanal). Ohne Konto bleibt das Ereignis **offen**, bis der Träger es als „informiert" dokumentiert —
die Pflicht wird nie stillschweigend übersprungen.

## Pflichten erinnern (§ 1863 / § 1865 BGB)

Betreuer:innen schulden dem Betreuungsgericht einen **jährlichen Bericht** (§ 1863) bzw. die **Rechnungslegung**
(§ 1865). OPCare führt das als **Nachweis-mit-Frist (Ampel)**: aus Intervall + letztem Bericht ergibt sich die
Fälligkeit — überfällig (rot), bald fällig (gelb). Erscheint im Leitungs-Dashboard *und* im Vertreter-Portal.

## Vertreter-Portal (read-only)

![Mein Bereich — Vertreter-Portal](portal.png)

Vertretungen mit Konto (Rollen *betreuer*/*angehoeriger*) bekommen ein eigenes, **read-only** Portal „Mein
Bereich": je zugeordnetem Bewohner nur die Daten ihrer Aufgabenkreise (Gesundheitssorge → Diagnosen/Allergien,
Vermögenssorge → Treuhand-Saldo, Post → Posteingang), die Ereignisse mit Informationsrecht und die eigene
Berichtspflicht. Eine serverseitige **Portal-Schranke** hält diese Konten von allen Staff-Routen fern (kein
Datenleck), nicht nur die UI. Stellvertretende Aktionen sind bewusst nicht möglich — § 1821 stellt die Wünsche des
Betreuten voran.

## Datenmodell

`Custodian` (rechtliche Vertretung, abgegrenzt vom Angehörigen-Kontakt → FHIR RelatedPerson) trägt `typ`,
`aufgabenkreise[]`, optionales `user_id`-Login, `gueltig_bis`, Gericht/Aktenzeichen und die Berichts-Frist.
`BewohnerEreignis` ist der Melde-Workflow-mit-Frist auf den Bewohner. Recherche + Norm-Mapping:
*docs/betreuungsrecht-vertretung.md*.
