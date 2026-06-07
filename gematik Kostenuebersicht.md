# gematik / TI-Kostenübersicht (opcare offiziell machen)

Was kostet es, opcare und seine TI-Module offiziell/zulassungsfähig zu betreiben? Zwei Sichten: **Einrichtung**
(Betreiber, der opcare nutzt) und **Hersteller** (opcare als Software offiziell machen). Stand 2026, Beträge netto,
Spannen wo keine Listenpreise öffentlich sind. **Ehrlich gekennzeichnet, wo Zahlen nicht öffentlich sind.**

> **Kern-Erkenntnis:** (1) Die **TI-Anbindung tatsächlich zu bauen** ist **Dev-Aufwand, keine Lizenzgebühr** —
> gematik liefert SDKs/Profile/Test-Suiten open-source ([github.com/gematik](https://github.com/gematik), s. Sicht 2a).
> (2) Für die **Einrichtung** deckt die **TI-Pauschale** der GKV (max. ~223 €/Monat) die laufenden Kosten bei
> Vollausstattung weitgehend. (3) Der einzige echte Hersteller-Gebührenposten ist die **Zulassung am Ende**
> (ISiP-Bestätigung fürs Pflege-Primärsystem) — **DiPA ist irrelevant** (Patienten-Apps, keine Einrichtungssoftware).

## Berechtigungsweg (Pflege)

SMC-B/eHBA über das **eGBR** (elektronisches Gesundheitsberuferegister) / Landesbehörden; Pflichtangabe **IK-Nummer**
(Institutionskennzeichen). Kartenherausgeber frei wählbar: D-Trust (Bundesdruckerei), medisign, T-Systems. **Ab 2026
nur noch ECC-Karten (G2.1)** — Pflichtaustausch bestehender Karten.

## Posten je Modul

| Posten | Einmalig | Laufend | opcare-Modul | Quelle/Hinweis |
|---|---|---|---|---|
| **SMC-B** (Institutionskarte) | — (Jahresoption) | ~77–92 €/Jahr | ZETA-Guard, ePA, KIM | medisign/D-Trust |
| SMC-B Ersatz/G2.1-Tausch | ~41–49 €/Karte | — | alle TI | Pflichtaustausch 2026 |
| **eHBA** (Pflegefachkraft) | — | ~84–100 €/Jahr je Karte | eSignatur | medisign |
| **TI-Anbindung** (TI-Gateway / „TI ohne Konnektor", TIaaS) | Setup **nicht öffentlich** | Cloud-Pauschale **nicht öffentlich** (~50–120 €/Mon. geschätzt) | TI 2.0, ZETA-Guard | CGM/Famedly — durch Pauschale refinanziert |
| **TI-Pauschale** (Erstattung GKV → Einrichtung) | ~40 €/Karte Verwaltung | **+ bis 223,47 €/Monat** (Grund 207,93 + 2× 7,77 eHBA, 2025; 2026 ~+3 %) | deckt alle TI-Module | GKV-SV TI-FV Pflege SGB XI |
| **KIM** (sichere Kommunikation) | **nicht öffentlich** | KIM-Adresse **nicht öffentlich** (~5–15 €/Mon. geschätzt; oft im Paket) | KIM-Konnektor | KIM-Pflicht für Abrechnung ab Dez. 2026 |
| **ePA** („ePA für alle") | — | **keine Zusatzkosten** über TI hinaus; Befüllpflicht für Pflege **noch nicht** (§§347/348 SGB V = Ärzte/KH) | ePA-Konnektor | freiwillige Nutzung möglich |
| **E-Rezept / E-Verordnung Pflegehilfsmittel** | — | keine direkten Mehrkosten (über TI/KIM) | E-Rezept-Konnektor | neues PHM-Vertragswerk ab 06/2025 |

## Sicht 1 — Einrichtung (Betreiber, laufend)

| Kategorie | ~ €/Monat | ~ €/Jahr |
|---|---|---|
| SMC-B (1) | 6,50 | 77 |
| eHBA (2, max. Zuschlag) | 14 | 168 |
| TI-Anbindung (geschätzt) | 50–120 | 600–1.440 |
| KIM (1 Adresse, geschätzt) | 5–15 | 60–180 |
| **− TI-Pauschale (GKV)** | **bis −223** | **bis −2.679** |
| **= Nettobelastung** | **~0 bis leicht negativ** | bei Vollausstattung gedeckt |

Bei Nicht-Nutzung aller Pflichtanwendungen (VSDM/ePA/KIM/eMP/eRezept) wird die Pauschale **halbiert oder entfällt**.

## Sicht 2a — TI-Anbindung tatsächlich BAUEN (gematik GitHub: Bausteine sind frei)

Damit die TI-Optionen in opcare nicht nur vorhanden, sondern **nutzbar** sind, braucht es die echte Anbindung an
die TI-Fachdienste. **gematik legt die Bausteine open-source auf [github.com/gematik](https://github.com/gematik)** —
d. h. die Anbindung ist **Entwickler-Integrationsaufwand (Personentage), keine Lizenzgebühr.** Repos je opcare-Track:

| Track | Was opcare braucht | gematik-Repo (frei) |
|---|---|---|
| **TI 2.0 / ZETA-Guard** (C0 gebaut) | Client gegen ZETA-Guard-API | **`zeta-sdk`** (Kotlin-Multiplatform), `zeta` (PEP/PDP-Referenz), `zeta-guard-ngx-pep` |
| ZETA lokal testen (ohne Live-Fachdienst) | Mock-Token + Test-Fachdienst + Suite | **`zeta-testfachdienst`** ✅ angebunden (opcare-Client spricht live dagegen, Port 8082), `popp-token-generator`, `zeta-tiger-testsuite` |
| **ePA für alle** | FHIR-Profile + VAU-Verschlüsselung | `ePA-Basic`/`ePA-Medication`/`ePA-XDS-Document`, **`lib-vau`** (Java), `api-ePA-Testtreiber` |
| **E-Rezept** | FHIR-Interface + Beispiele | **`api-erp`**, `eRezept-Examples` |
| **VSDM** | Profile/OpenAPI | `spec-VSDM2` |
| **Validierung + Zulassungs-Tests** | Ressourcen validieren, Approval prüfen | **`app-referencevalidator`** ✅ integriert (opcare FHIR **6/6 konform**, offline), `app-PkiTestsuite` (Fachdienst-Tests, n/a), **TIGER** |

→ Die ZETA-Anbindung lässt sich mit `zeta-sdk` + `popp-token-generator` + `zeta-testfachdienst` **lokal komplett
bauen und testen, bevor irgendeine Gebühr fällig wird**. Der echte Kostentreiber ist der **Eigenentwicklungs-Aufwand**
(Integration dieser SDKs/Profile in opcare), plus Test-Karten + RU-Zugang, plus am Ende die einmalige Zulassung (unten).

**Auth lokal testen — ohne etwas zu bestellen (Research):**
- **Test-TSL frei** (`download-test.tsl.ti-dienste.de`, kein Login). Es gibt aber **kein frei downloadbares gültiges
  Test-SMC-B-P12**.
- **Voller ZETA-Auth-Flow lokal grün OHNE Karte = JA, via Mock:** `zeta-sdk` erlaubt Injektion eines eigenen
  `SubjectTokenProvider`; Software-Attestation ersetzt TPM, PoPP per `popp-token-generator` (Mock), ZETA-Guard lokal
  aus `gematik/ZETA` (Docker). Die EINZIGE karten-abhängige Stelle (Subject-Token, Rolle-OID Pflege) wird gemockt.
- **Echte Identität (für RU-Konformität):** physische **Test-SMC-B ~35 € im gematik-Onlineshop (KEIN Vertrag)** +
  kostenlose **Member-ID** (`idp-registrierung@gematik.de`, ~5 Werktage). Das ist die Mindest-Außengrenze.
- **TI 2.0 & Karte:** Konnektor entfällt; physische SMC-B wird **nicht** abrupt abgelöst — **HSM-B** / **SM-B ORG**
  (kartenlose Software-Identität) sind 2026 **Pilot/FUT**. Die Institutions-Identität bleibt zwingend, nur die Form
  wechselt (Karte → HSM/Software). **VPN:** klassischer IPSec-Zugangsdienst **entfällt** bei ZETA (Zero-Trust + TLS).

## Sicht 2 — opcare als Hersteller offiziell machen (relevant: ISiP-Bestätigung)

opcare ist **Primärsystem Pflege** → Weg ist die **gematik-Bestätigung ISiP** (§§ 373/387 SGB V; seit 01.07.2024
für bestätigungsrelevante Systeme Pflicht). **NICHT** DiPA (Patienten-App) und **nicht** Komponenten-Zulassung.

| Posten | Einmalig | Laufend | Quelle/Hinweis |
|---|---|---|---|
| **ISiP-Bestätigung** (gematik-Shop) | **nicht öffentlich** (Telematikgebührenverordnung; analog ISiK ~niedrig 4-stellig, Schätzung 1.500–5.000 € + USt.) | Re-Bestätigung je Modul/Release | gematik ISiP-Shop / auf Anfrage |
| Testhub / Referenzumgebung (RU) | i. d. R. **kostenlos** (ECC-Testwochen Q2/2026 kostenlos) | — | gematik Teststrategie 2.0 |
| ZETA-Guard / TI-2.0-Entwicklung | Eigenaufwand (opcare C0 begonnen) | Wartung/Updates | intern |
| SMC-B-Testzertifikat | ~77–92 €/Jahr | — | medisign Testinstanz |
| ePA-Konformitätsbewertung | **derzeit gebührenfrei** (gematik-Rollout) | künftige Module auf Anfrage | gematik INA |
| Pen-Test / Sicherheitsgutachten | **nicht Pflicht** für ISiP-Primärsystem (empfohlen, Track B / BSI-Meldepflicht) | periodisch | PwC/TÜV — bei Komponenten-Zulassung |

**Nur falls opcare je eigener TI-Dienst würde (KEIN aktuelles Ziel):** TI-Gateway-Zulassung **30.000 € + USt.**,
KIM-Dienst **10.600 € + USt.**, Sicherheitsgutachten **~20.000–80.000 €**. → Komponenten-Zulassung gesamt 50.000–115.000 €.

## Gesamt-Größenordnung

- **Einrichtung:** einmalig ~200–500 € (Kartenanträge/Setup); laufend durch TI-Pauschale **weitgehend gedeckt (~0)**.
- **opcare als ISiP-Primärsystem offiziell:** einmalig ~**1.500–5.000 €** (ISiP-Bestätigung, nicht öffentlich) +
  Eigenentwicklung ZETA/TI 2.0; laufend gering (Re-Bestätigungen); ePA-Konformitätsbewertung derzeit kostenlos.
- **DiPA: irrelevant** für opcare (Verwaltungssoftware ≠ Patienten-App).

## Unsicherheiten (ehrlich)

ISiP-Bestätigungsgebühr, KIM-Adresspreise und TI-Gateway-Monatskosten sind **nicht öffentlich gelistet** (gematik-Shop
/ Anbieter auf Anfrage). TI-Pauschale 2026: ~+3 % nach TI-FV-Anpassung erwartet, finaler Satz noch nicht publiziert.
Geschätzte Spannen sind als solche gekennzeichnet, nicht als Festpreise.

## Quellen

gematik FAQ Pflege · medisign Preisblatt · D-Trust SMC-B · GKV-SV TI-Finanzierungsvereinbarung Pflege SGB XI ·
gematik ISiP-Fachportal/Shop · gematik INA ePA-Konformitätsbewertung · gematik Gebührenübersicht Komponenten ·
BfArM DiPA · CGM/Famedly TI-Pflege · PwC TI-Sicherheitsgutachten. (Links siehe Recherche-Protokoll der Session.)

> Verwandt im Wiki: TI 2.0 / ZETA-Guard, Konnektoren, QDVS-Export, ePA-Anbindung.
