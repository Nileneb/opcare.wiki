# Interner Chat (Team-Kommunikation)

Schnelle interne Nachrichten im System, damit Mitarbeitende nicht auf WhatsApp ausweichen. Eigene Domäne
`Communication`, Route `/chat`, Header-Glocke mit Ungelesen-Zähler.

![Interner Chat](chat.png)

## Funktion

- **4 Konversationsarten:** Direkt (1:1), Gruppe (ad-hoc), Station/Wohnbereich (offener Beitritt),
  Ankündigung (Leitung → alle; nur `admin`/`super-admin` dürfen posten).
- **Zwei-Spalten-Screen:** links Konversationsliste mit Ungelesen-Badges + „Neu" (Direkt/Gruppe/Station/
  Ankündigung), rechts Thread + Eingabe. Eigene Nachrichten hervorgehoben, **Zurückziehen** der eigenen
  Nachricht innerhalb 15 min (danach als Platzhalter „🚫 zurückgezogen").
- **Header-Glocke** mit Ungelesen-Zähler (neben den Benachrichtigungen).

## Datenschutz

- **Tenant-isoliert**, **kein Activity-Log** (Chat ist privat), Portal-/Betreuer-Nutzer ausgeschlossen.
- **Kein Bewohner-Bezug, nur Text** — Bewohner-Bezogenes bleibt in SIS/Ereignis/Beschwerde, Fotos in den
  Bewohner-Medien. Verhindert Schatten-Doku.

## Realtime (Reverb/Echo, End-to-End verifiziert)

Neue Nachrichten kommen **in Echtzeit per WebSocket** an — Laravel **Reverb** serverseitig + Laravel **Echo** im
Frontend (`resources/js/echo.js`, via `@vite` geladen). Das Broadcast-Event `NachrichtGesendet` (privater
Mitglieder-Kanal `konversation.{id}`, Auth in `routes/channels.php` über Tenant + `istMitglied`) wird über Horizon
an Reverb gepusht; Chat-Thread, Seitenleiste und die Benachrichtigungs-Glocke abonnieren **alle** Kanäle der Person
und refreshen sofort beim Eintreffen. Bewiesen per Browser-Test: eine serverseitig gesendete Nachricht erscheint
ohne Reload live im Thread.

Ein **langsamer Livewire-Poll** bleibt als reiner Ausfall-Fallback (Thread 30 s, Glocke 60 s), falls die
WS-Verbindung mal abbricht — nicht mehr der Hauptpfad.

> **Docker-Hinweis:** Der Browser verbindet sich über `REVERB_HOST` (z. B. `localhost:8080`), der Server postet
> Events intern über `REVERB_INTERNAL_HOST` (Compose-Servicename `reverb`). Die `VITE_REVERB_*`-Werte werden als
> Build-Args ins JS-Bundle gebacken; die CSP (`connect-src`) erlaubt den Reverb-WS-Origin.

## Modell

- `Konversation` (`darfSchreiben`/`istMitglied`/`letzteNachricht`), `KonversationTeilnehmer`
  (`zuletzt_gelesen_am`/`darf_schreiben`), `Nachricht` (`geloescht_am`). Services: DirektnachrichtOeffnen (Dedupe),
  GruppeErstellen, StationskanalBeitreten, AnkuendigungskanalHolen, NachrichtSenden, NachrichtZurueckziehen,
  KonversationGelesen, UngeleseneZaehler.

Kein E-Mail/Mailserver (bewusst verworfen — Betriebs-/Security-Last); für gesetzeskonforme externe Mail im
Gesundheitswesen steht KIM.
