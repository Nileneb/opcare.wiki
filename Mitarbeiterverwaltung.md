# Mitarbeiterverwaltung & Personalakte

Alles, was Mitarbeitende betrifft, an einer Stelle — die **Personalakte ist 1:1 an den App-Benutzer**
gekoppelt, also direkt an die Rollenverwaltung. Die Feldstruktur ist der genormte deutsche
**Personalfragebogen** (nicht erfunden, sondern adoptiert).

## Mitarbeitende: Liste + Rollen + Personalakte

Anlegen, Rolle vergeben, Qualifikation/Pensum auf einen Blick, „Personalakte" öffnen.

![Mitarbeitende](mitarbeitende.png)

## Vollständige Personalakte (sektioniert)

Persönliche Angaben · Steuer (ELStAM) · Sozialversicherung · Bankverbindung · Beschäftigung & Vertrag ·
Qualifikation & Pflege-Compliance (inkl. **Masernschutz § 20 IfSG**). Die Rolle wird oben direkt mitgepflegt.

![Personalakte](personalakte.png)

**Datenschutz:** Steuer-ID, Sozialversicherungsnummer und IBAN werden **at rest verschlüsselt** gespeichert
(`encrypted`-Cast, Track B). Mandantentrennung + Policy-Schutz (admin-only, IDOR → 403).

## Kopplung an den Dienstplan

Das Vertrags-**Pensum** (Wochenstunden) erscheint im Dienstplan als **Soll-Ist** je Mitarbeiter:in —
geplante Stunden gegen die vertragliche Wochenarbeitszeit (Über-Pensum rot). So schließt die Personalakte
direkt an die [[Dienstplan Arbeitsrecht|ArbZG-Prüfung]] an.

![Dienstplan mit Soll-Ist](dienstplan.png)

## Architektur

Domäne `App\Domains\Personnel`: `EmployeeProfile` (hasOne am User, tenant-scoped, sensible Felder
verschlüsselt) + Enums (Steuerklasse, Beschäftigungsart, Qualifikation, Masernschutz …). Die Personalakte-UI
ist **datengetrieben** aus einer Feld-Definition — neue Felder = ein Eintrag, kein neues Formular.
Teil der Vision [[Ein Altenheim eine App]].
