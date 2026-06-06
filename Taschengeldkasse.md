# Taschengeldkasse / Barbetragsverwaltung (§ 27b SGB XII)

Das Heim verwaltet das Bargeld der Bewohner:innen (z. B. von Angehörigen für Friseur/Fußpflege hinterlegt)
**treuhänderisch** — bewohnerbezogen, **getrennt vom Einrichtungsvermögen**, mit lückenlosem Buchungsjournal,
Budget-Setzungen und monatlicher Rechnungslegung. Schließt **Audit-Lücke #6** (Barbetragsverwaltung).

![Taschengeldkasse](taschengeldkasse.png)

## Rechtsgrundlagen (per Legal Data Hunter belegt)

- **§ 27b SGB XII** — Anspruch auf einen angemessenen **Barbetrag** für Leistungsberechtigte in Einrichtungen
  (das „Taschengeld") — die treuhänderisch verwaltete Geldquelle.
- **Heimsicherungsverordnung (HeimSiV)** — Bundes-Blaupause für getrennt verwaltete Bewohnergelder:
  **§ 8** Sonderkonto „getrennt von seinem Vermögen … für Rechnung des einzelnen Bewohners" + Pfändungs-/
  Insolvenz-Benachrichtigung; **§ 15** Rechnungslegung; **§ 17** prüfungsfähige Aufzeichnung *je Bewohner*
  (Einzelbelegpflicht); **§ 16/§ 19** jährliche Prüfung + Bericht an die Heimaufsicht; **§ 20** Verstoß =
  Ordnungswidrigkeit.
- **Pflege-Buchführungsverordnung (PBV)** — GoB der Pflegeeinrichtungen. Landesheimrecht (z. B. BbgPBWoG)
  verankert die Heimaufsicht.

## Was die Oberfläche kann

- **Treuhandkonto je Bewohner:in** (optionale IBAN des Sonderkontos), genau eines pro Person.
- **Buchungsjournal** (append-only): Einzahlung / Auszahlung / Korrektur mit fortlaufender Nummer,
  fortgeschriebenem Saldo, **Pflicht-Verwendungszweck** und Beleg-Nr. Das Guthaben kann nicht überzogen
  werden; Buchungen sind unveränderbar (Korrektur = neue, begründete Gegenbuchung).
- **Budget-Setzungen** je Kategorie (Friseur, Körperpflege, Kleidung, Freizeit, Barauszahlung …) **oder als
  Gesamtbudget**, mit Warn-Schwelle und optionaler **harter Sperre**. Die Ampel zeigt grün/gelb/rot; eine
  gesperrte Auszahlung über das Limit wird **blockiert** (keine stille Überschreitung).
- **Monatliche Rechnungslegung**: Anfangs-/Endbestand + Summen, gesperrt als prüffähiger Nachweis für
  Heimaufsicht/Betreuungsgericht.

Zugriff nur für Verwaltung/Buchhaltung (Rolle `admin`/`buchhaltung`).

## Anbindung VLM-Beleg-Capture

Die Beleg-Nr. ist die Naht zur geplanten [[AI-Services-Plan]]-VLM-Beleg-Capture: Foto eines Belegs →
Vorschlag „Auszahlung" → Budget-Prüfung → berechtigte Bestätigung bucht.

Siehe **[[Buchhaltung Warenwirtschaft]]**, **[[BtM Nachweis]]** (gleiches append-only-Journal-Muster),
**[[Norm Recherche Backlog]]**.
