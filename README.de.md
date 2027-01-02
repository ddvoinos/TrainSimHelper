![TrainSimHelper](docs/cover.png)

# TrainSimHelper

[English](README.md) · Deutsch · [Русский](README.ru.md)

Ein kostenloser Begleiter für Train Sim World 7 unter Windows. Dein Zug macht seine Ansagen, die Strecke läuft auf einer Live-Karte mit und dein Handy wird zum zweiten Bildschirm.

**[Herunterladen](https://github.com/ddvoinos/TrainSimHelper/releases/latest)** · [Kaffee spendieren](https://ko-fi.com/dvoinos)

## Was es kann

**Ansagen.** Gong, nächster Halt, Gleis, Anschlüsse, Ausstiegsseite, Verspätung, Halt vor einem Signal, Bordrestaurant. ICE, IC, RE, RB, S-Bahn, FlixTrain und TGV haben jeweils eigene Texte und einen eigenen Gong. Züge in Großbritannien und den USA sprechen Englisch. Der TGV spricht Französisch, Englisch und Deutsch.

**Anzeige über dem Spiel.** Geschwindigkeit, nächste Limits und Signale, Neigung, Bremspunkt, Ankunft und Verspätung. Größe, Platz auf dem Bildschirm, Sprache und Transparenz des Hintergrunds wählst du selbst.

![Anzeige](docs/panel.png)

**Live-Karte.** Dein Zug, deine Strecke mit allen Halten, Gleise und Geschwindigkeiten, am PC und auf dem Handy.

**Handy.** Code in den Einstellungen scannen, eine App brauchst du nicht. Das Handy zeigt Karte, Führerstand und Fahrt und macht Ansagen auf Knopfdruck. Wenn du es am PC erlaubst, bedient es auch Fahrhebel, Bremse und Pfeife, sofern der Zug sich von außen steuern lässt.

![Handy](docs/phone.png)

**Fahrtengenerator.** Auf „Drehen“ drücken und eine neue Fahrt auf einer deiner Strecken bekommen: Zug, Halte, Gleise, Uhrzeit und Wetter. Du kannst auch alles selbst festlegen. Die Fahrt erscheint im Szenarioplaner des Spiels.

![Fahrtengenerator](docs/generator.png)

**„Fährt nicht?“** Liest die Schalter in deinem Führerstand und sagt dir, welcher den Zug aufhält.

**Spiel starten.** Bei der Steam-Version öffnet ein Knopf Train Sim World mit deinen Startoptionen.

**Logbuch.** Strecke, Pünktlichkeit, Rekorde und Erfolge. Aus jeder Fahrt wird auf Wunsch ein Bild oder ein Video von 15 Sekunden.

![Fahrt](docs/trip.png)

## Installation

1. Lade `TrainSimHelper-Setup.exe` herunter und starte die Datei. Administratorrechte sind nicht nötig.
   Windows zeigt vielleicht eine blaue Warnung vor einem unbekannten Herausgeber, weil die Datei kein bezahltes Zertifikat hat. Wähle „Weitere Informationen“ und dann „Trotzdem ausführen“.
2. Trage beim Spiel die Startoption `-HTTPAPI` ein. Steam: Rechtsklick auf das Spiel, Eigenschaften, Startoptionen. Epic Games: drei Punkte neben dem Spiel, Verwalten, Startoptionen. Danach das Spiel neu starten.
3. Wähle in den Anzeigeeinstellungen des Spiels den randlosen Vollbildmodus.
4. Starte das Spiel, dann TrainSimHelper, und setz dich in einen Führerstand.

Beim ersten Start führt dich das Programm durch diese Schritte. Der Knopf „Stimmen herunterladen“ holt die deutsche, englische und französische Stimme von Windows, dafür fragt Windows einmal nach Erlaubnis.

Du brauchst Windows 10 oder 11 und Train Sim World 7 von Steam oder Epic Games. Wenn du das Spiel selbst im Microsoft Store gekauft hast: Diese Version des Spiels hat kein Feld für Startoptionen, deshalb kann sich das Programm vielleicht nicht mit ihr verbinden.

## Gut zu wissen

- Das Programm ändert die Dateien des Spiels nie. Der Generator legt nur neue Szenarien in deinen Spielständen an.
- Kein Konto, keine Werbung, keine Datensammlung. Das Logbuch bleibt auf deinem PC.
- Aus dem Internet kommen Kartenbilder (OpenStreetMap, OpenRailwayMap), Gleislagen (OpenFreeMap), Sehenswürdigkeiten am Weg (Wikipedia), die Suche nach Updates und die Stimmen von Windows. Nachrichten an den Autor schickst nur du selbst ab.
- Updates sind signiert. Das Programm installiert sie nur, wenn du den Knopf drückst und die Signatur stimmt.
- Die Handyseite ist aus, bis du sie einschaltest. PC und Handy müssen im selben Netz sein, und die Adresse enthält einen geheimen Code.

Etwas funktioniert nicht, oder du hast eine Idee? Einstellungen, „Problem melden“.

## Lizenz

Kostenlos für den privaten Gebrauch, siehe [LICENSE.txt](LICENSE.txt). Teile von Dritten behalten ihre eigenen Lizenzen, siehe [THIRD-PARTY.txt](THIRD-PARTY.txt).

TrainSimHelper ist ein inoffizielles Fanprojekt und steht in keiner Verbindung zu Dovetail Games oder einem Bahnunternehmen. Train Sim World ist eine Marke von Dovetail Games. Mit TrainSim-Helper von Havner, einem Programm für den Train Simulator Classic, hat es ebenfalls nichts zu tun.
