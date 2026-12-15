# Gabo

Ein Online-Kartenspiel für 2 bis 8 Personen, nach unseren Hausregeln. Keine Anmeldung, kein Konto: Einer erstellt einen Tisch, die anderen treten mit dem Link oder dem Tisch-Code bei.

**Spielen:** https://maximilianlohbeck.github.io/gabo/

## So funktioniert's

1. Name eingeben und **Tisch erstellen**. Du bist Gastgeber.
2. Mit **Link teilen** den Link an die Mitspieler schicken.
3. Spielmodus wählen: **Offenes Spiel** oder **Langzeitspiel** mit Punkteziel (z. B. 300).
4. **Spiel starten**.

Der Gastgeber muss die Seite offen lassen, solange gespielt wird. Ein Langzeitspiel kann er nach dem Neuöffnen mit „Tisch … wieder öffnen“ fortsetzen. Wer zurückkommt, gibt denselben Namen ein und bekommt seinen Platz zurück.

## Technik

- Alles steckt in einer Datei: `index.html`.
- Die Geräte verbinden sich direkt per WebRTC über [PeerJS](https://peerjs.com/) (eingebunden, Version 1.5.5). Zum Verbinden wird der kostenlose öffentliche PeerJS-Server genutzt.
- Der Gastgeber hält den Spielstand und speichert ihn in seinem Browser.
