# AI-Services-Plan: Ollama, whisperX-mcp & VLM-Beleg-Capture

> **Status 2026-06-06: nur dokumentiert, noch nicht implementiert.** Umsetzung in eigener Session.
> Voll-Spezifikation im Repo: `docs/ai-services-plan.md`.

opcare nutzt bereits AI im **Speech-Modul** (`WhisperMcpTranscriber` + `OllamaTextOptimizer`/`OllamaStructurer`).
Dieser Plan macht die Dienste prod-deploybar, ergänzt VLM-Beleg-Capture und skizziert Budget-Setzungen.

## 1. Ollama & whisperX-mcp als Container mit Port-Healthcheck

**Invariante (CLAUDE.md):** Ollama läuft **nie** als GPU-Docker-Service auf dem GPU-losen Server. Prod routet
intern auf den LAN-GPU-Host `192.168.178.11:11434`, Dev auf `localhost:11434`. Modelle aus dem `ModelRouter`,
nicht aus `OLLAMA_MODEL`-env.

→ Die Dockerfiles sind **dünne Client-/Gateway-Container** (kein GPU-Workload im Image). Der **erste
Build-Schritt ist ein Healthcheck gegen den Standard-Port des bereits laufenden Upstream-Dienstes** und bricht
den Build ab, wenn der Endpoint nicht antwortet.

| Dienst | Dev-Port | Prod-Upstream |
|---|---|---|
| Ollama | `localhost:11434` | `192.168.178.11:11434` |
| whisperX-mcp | `localhost:8099` | eigener whisperx-mcp-Host (Bearer-Token) |

**Fallen:** Port 8099 kollidiert mit `APP_PORT` im Compose; `config/speech.php` `WHISPER_URL`-Default ist heute
`:8000`; `OLLAMA_MODEL`-env widerspricht der ModelRouter-Invariante → Cleanup bei Umsetzung.

## 2. VLM-Beleg-Capture (nur Backend-Logik)

`Foto hochladen → AI analysiert → Vorschlag, wo in der DB einsortieren → Mensch bestätigt (nur mit Berechtigung)`

- Upload über den vorhandenen `AttachmentService` (Strang A, MinIO).
- `BelegAnalyzer` ruft ein Ollama-VLM (`/api/generate`, `images`), liefert **striktes JSON, keine Halluzination**.
- `EinsortierungsVorschlag` (Status `vorgeschlagen`) — **erst die berechtigte Bestätigung schreibt den
  Zieldatensatz** (keine stillen AI-Schreibvorgänge).
- Bestätigung gegated über `Befugnis::darfKey($user, 'beleg_einsortieren')` — analog SIS/Medikation/BtM.
- Kein Frontend in dieser Iteration; Fake-VLM-Adapter (`SPEECH_FAKE`-Muster) für dev/test ohne GPU.

## 3. Budget-Setzungen (Taschengeldkasse)

Bezug: Taschengeld-/Barbetragsverwaltung (§ 27b SGB XII, Treuhand — Audit-Lücke #6).
- Budget je Treuhandkonto (Kategorie/Zeitraum) mit **Warn-/Sperr-Ampel** bei Überschreitung.
- Verzahnt mit §2: Foto-Beleg → Vorschlag „Auszahlung" → Budget-Prüfung → berechtigte Bestätigung bucht.
- Generisches Muster, später auch für Wirtschaftsbudgets der Buchhaltung.

## Reihenfolge

1. Dienste-Container (Dockerfiles + Pre-Flight-Healthcheck) → 2. VLM-Capture-Backend → 3. Taschengeld + Budget.

Siehe **[[Norm Recherche Backlog]]**, **[[Skill Baum Berechtigungsmatrix]]**, **[[Inbetriebnahme]]**.
