# Norm-Recherche-Backlog (Stand 2026-06-06)

Tiefenrecherche zu den noch unvollständigen Bereichen über die Pflege hinaus — quellengestützt und
adversarial gegengeprüft. **Spezifikations-/Backlog-Quelle, noch nicht implementiert.** Volldoku im Repo:
`docs/recherche-normen-erweiterung-2026-06.md`. Umsetzung folgt demselben Muster: *Norm als Daten · Domäne
isoliert · rollenbasiert · im CI grün*.

> Föderalismus: Heimrecht, Hygienebeauftragte, Nachtdienst-Schlüssel, Fachkraftquoten sind landesrechtlich
> (PfleWoqG BY, WTG NRW, WTPG BW …). Alle Default-Werte bleiben mandanten-/bundesland-überschreibbar.

## Sechs Recherche-Stränge

1. **Arbeitsschutz** (materiell, über ArbZG hinaus): Gefährdungsbeurteilung inkl. psychischer Belastung
   (§5/§6 ArbSchG), Vorsorgekartei (ArbMedVV), Unterweisungs-Fristen (§12), BEM (§167 SGB IX), Mutterschutz
   im Dienstplan (MuSchG), Gefahrstoffverzeichnis (GefStoffV), Brandschutz-/Ersthelfer-Schicht-Check.
2. **Gesundheitsförderung**: BGM/BGF (§20b SGB V, bis 600 €/MA steuerfrei) + **§5 SGB XI Bewohner-Prävention**
   — von der Pflegekasse mitfinanziert (Erlösquelle!), 5 Handlungsfelder, Verwendungsnachweis-Export.
3. **Personalbemessung §113c (PeBeM)**: Betreuungsschlüssel im Dienstplan. PAW-Tabelle (Pflegegrad-Mix ×
   Qualifikation QN1+2/QN3/QN4 → VZÄ), Soll-vs-Ist-Ampel je Schicht. Nachtdienst/Fachkraftquote landesrechtlich.
4. **Positive Schichtregeln**: zweite Engine nach der ArbZG-Hartprüfung (§6 ArbZG verweist auf
   arbeitswiss. Erkenntnisse, BAuA/BGHM/DGAUM). 12 Default-Regeln: Vorwärtsrotation, Freiblöcke,
   Wochenend-Gerechtigkeit, Quick-Return-Vermeidung, max. Nachtschichten in Folge — datengetrieben, editierbar.
5. **Datei-/Foto-Upload (MinIO)**: Enabler für viele Audit-Punkte. Bucket-pro-Tenant, Presigned URLs,
   Einwilligungs-/Löschkonzept (Art. 9 DSGVO, §22 KUG, §630f BGB: 10/30 Jahre). Reine Archivierung ≠ Medizinprodukt.
6. **Vollständigkeits-Audit** — Top-10-Lücken nach Rechtsrisiko × Machbarkeit:

| Prio | Lücke | Norm | Basis |
|---|---|---|---|
| 1 | BtM-Nachweisführung | BtMVV §13 | Medikation |
| 2 | FEM-Genehmigungsworkflow | §1831 BGB | CareEvent |
| 3 | Qualitätsindikatoren-Export | §113b SGB XI | QDVS/DAS |
| 4 | Medizinprodukte (Bestandsverz., STK/MTK) | MPBetreibV 2025 | Facility |
| 5 | Datenschutz operativ (VVT/AVV/Datenpanne) | DSGVO 30/28/33 | Security |
| 6 | Barbetragsverwaltung (Treuhand) | §27b SGB XII | Buchhaltung |
| 7 | Beschwerde + Gewaltschutz | §114 SGB XI, QPR 2024 | (neu) |
| 8 | Hygiene operativ + MRE-Status | §23/§36 IfSG, KRINKO | QM→Modul |
| 9 | Brandschutz + Evakuierungsklassen | DIN 14096, LBO | Personal+Bewohner |
| 10 | Heimbeirat + WBVG-Vertrag | HeimmwV, WBVG | Stammdaten |

## Wiederkehrende Bau-Muster (einmal bauen, vielfach nutzen)

- **Nachweis-mit-Frist** (Unterweisung, Vorsorge, STK/MTK, Legionellen, Räumungsübung)
- **Dokument-mit-Version + Freigabe** (Hygieneplan, Brandschutzordnung, Betriebsanweisung) → MinIO-Modul
- **Genehmigungs-/Melde-Workflow mit Behörden-Frist** (FEM, Datenpanne 72 h, Heimaufsicht, BtM-Monatsabschluss)
- **Datengetriebene Wert-/Regel-Kataloge** (PAW-Tabelle, Schichtregeln, ArbZG)

**Empfohlene Reihenfolge:** MinIO-Modul (Enabler) → Betreuungsschlüssel + Schichtregeln →
Nachweis-mit-Frist (Arbeitsschutz) → §5-SGB-XI-Prävention → BtM + FEM.

Teil der Vision [[Ein Altenheim eine App]].
