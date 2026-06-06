# Dokumente & Fotos (Upload + Freigabe)

Bewohner-Dokumente und -Fotos hochladen, kategorisieren und **bei Bedarf protokolliert freigeben**. Das
Storage-Backend ist konfigurierbar: lokal (Default) oder **MinIO** (self-hosted, S3-kompatibel) — ohne Code-Änderung.

![Dokumente & Fotos](dokumente.png)

## Funktion

- **Upload** je Bewohner mit **Kategorie** (Wundfoto, Befund/Arztbrief, Vertrag, Profilfoto, Sonstiges).
- Die Kategorie steuert die Pflichten:
  - Wundfoto/Befund = medizinisch → **10-Jahres-Aufbewahrung** (§ 630f BGB), Frist wird automatisch gesetzt.
  - Profilfoto → **ausdrückliche Einwilligung** Pflicht (§ 22 KUG + Art. 9 DSGVO), Einwilligungsgeber wird erfasst.
- **Freigabe „bei Bedarf"**: erzeugt einen **signierten, ablaufenden Link** (kein öffentlicher Bucket) und
  protokolliert jede Freigabe (Empfängertyp Arzt/Angehörige/Behörde/intern, Empfänger, Ablauf, Zugriff) — DSGVO-Auditpflicht.
- **Download** und Löschen direkt in der Liste; Tenant-Scope/IDOR-Schutz beim Abruf.

## Storage: lokal ↔ MinIO

Die Dateien liegen in der spatie-`documents`-Collection auf einer konfigurierbaren Disk
(`OPCARE_MEDIA_DISK`): `media` (lokales Dateisystem, Default — läuft ohne Zusatzdienst) oder `minio`
(Objektspeicher; Docker-Services `minio` + `minio-init` sind im Compose-Stack enthalten, Bucket privat).
Passt zur „kein Cloud-Zwang"-Philosophie — self-hosted, kein AVV.

## Architektur

Domäne `App\Domains\Masterdata`: `DokumentKategorie`-Enum, `AttachmentService` (Upload/Freigabe/Löschen),
`MediaShare` (Freigabe-Protokoll), `MediaDownloadController` (signierter, tenant-geprüfter Download),
Livewire `ResidentMedia` (Panel auf der Bewohner-Detailseite). Recherche-Strang A der
[[Norm Recherche Backlog]]-Umsetzung.
