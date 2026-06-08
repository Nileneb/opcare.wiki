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

## Realtime (ehrlich)

Reverb läuft serverseitig, aber Laravel Echo ist im Frontend nicht verdrahtet (auch die Benachrichtigungs-Glocke
pollt). v1 liefert neue Nachrichten per **Livewire-Polling** (Thread 10 s, Glocke 30 s); das Broadcast-Event
`NachrichtGesendet` (privater Mitglieder-Kanal `konversation.{id}`) wird trotzdem gefeuert, damit eine spätere
Echo-Push-Schicht ohne Umbau andockt.

## Modell

- `Konversation` (`darfSchreiben`/`istMitglied`/`letzteNachricht`), `KonversationTeilnehmer`
  (`zuletzt_gelesen_am`/`darf_schreiben`), `Nachricht` (`geloescht_am`). Services: DirektnachrichtOeffnen (Dedupe),
  GruppeErstellen, StationskanalBeitreten, AnkuendigungskanalHolen, NachrichtSenden, NachrichtZurueckziehen,
  KonversationGelesen, UngeleseneZaehler.

Kein E-Mail/Mailserver (bewusst verworfen — Betriebs-/Security-Last); für gesetzeskonforme externe Mail im
Gesundheitswesen steht KIM.
