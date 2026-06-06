# Hygiene & MRE-Surveillance (§ 23 IfSG)

§ 23 IfSG verpflichtet stationäre Pflegeeinrichtungen zu einem **Hygieneplan** und zur **fortlaufenden
Aufzeichnung** nosokomialer Infektionen und resistenter Erreger. OPCare bildet beides als App-Logik ab — und
verfolgt die Meldepflicht aktiv, damit sie nie stillschweigend übergangen wird.

![Hygiene & MRE-Surveillance](hygiene.png)

## Hygieneplan (Dokument-mit-Freigabe)

Der einrichtungsspezifische Hygieneplan (§ 23 Abs. 5 IfSG) wird **versioniert und freigegeben**. Aus dem
Freigabedatum + Revisions-Intervall ergibt sich die **Revisions-Ampel**: ein Entwurf (nie freigegeben) ist rot,
nach Freigabe wird rechtzeitig vor der nächsten Revision gelb/rot.

## MRE-/Infektions-Surveillance (§ 23 Abs. 4)

Je Bewohner:in werden Erreger-Befunde geführt: der **Erreger** (mit Markierung der multiresistenten Erreger —
MRSA, VRE, 3/4MRGN — für die KRINKO-Maßnahmen), die **Art** (Besiedlung, Infektion, *nosokomiale Infektion* =
hier erworben, bewertungspflichtig), Feststellungsdatum, Maßnahmen. Die Liste wird änderungsarm geführt: ein
Befund wird erfasst und später aufgehoben (Sanierung/Genesung).

| Zustand | Ampel |
|---|---|
| aktiv & meldepflichtig, noch nicht gemeldet | rot |
| aktiv | gelb |
| aufgehoben (saniert/genesen) | grün |

## Meldepflicht (§§ 6/7 IfSG)

Beim Erfassen schlägt der Erreger die Meldepflicht vor (z. B. Norovirus, Influenza, SARS-CoV-2, Tuberkulose,
Skabies) — die Fachkraft entscheidet je Fall. Ein meldepflichtiger Befund bleibt **rot**, bis die Meldung ans
Gesundheitsamt dokumentiert ist. Die/der Hygienebeauftragte ist im
[[Beauftragten-Register|Skill Baum Berechtigungsmatrix]] hinterlegt (§ 23 IfSG / DGKH).

## Datenmodell

`Hygieneplan` und `InfektionsBefund` (Domain `Hygiene`), tenant-gescopt, nur Leitung/Pflegefachkraft. Recherche +
Norm-Mapping: *docs/hygiene-mre.md*.
