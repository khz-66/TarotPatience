PATIENCE 52 / TAROT 78
README – Bedienung und Spielregeln (aktueller Teststand)
=======================================================

1. START
--------
Die Anwendung besteht aus einer HTML-Datei und läuft lokal in einem
Browser, z. B. Chrome auf Android. Keine p5.js-Bibliothek erforderlich.
HTML-Datei öffnen. Unter „Spiel“ Klondike 52 oder Tarot 78 (Test)
wählen. Passendes Demo-Deck auswählen oder eigene Karten laden.

2. BEDIENUNG
------------
• „Neues Spiel“ mischt und verteilt die Karten neu.
• Eine offene Karte antippen, dann den gewünschten Zielstapel antippen.
• Eine korrekt sortierte offene Kartenfolge kann gemeinsam bewegt werden.
• „Rückgängig“ macht den letzten gespeicherten Zug rückgängig
  (bis zu 100 Spielstände).
• Auf den verdeckten Nachziehstapel oben links tippen: eine Karte wird
  auf den offenen Ablagestapel gelegt. Ist der Nachziehstapel leer,
  werden die übrigen Ablagekarten zurückgedreht; erneutes Durchgehen
  ist möglich.
• „Deckübersicht“ zeigt die Karten; erneut tippen führt zum Spiel zurück.
• „Kürzel“ schaltet die kleinen Kartenbeschriftungen ein und aus.
• Die Steuerung erfolgt durch Antippen/Klicken, nicht durch Ziehen mit
  dem Finger (kein Drag-and-drop).

3. EIGENE DECKS LADEN
--------------------
„Eigene Bilder“ wählen und einen Ordner mit Kartengrafiken auswählen.
Unterordner werden bei unterstützter Ordnerauswahl mit erfasst.
Unterstützt werden PNG, JPG und JPEG.
Dateinamen: DECK FARBE WERT.jpg, alternativ mit Unterstrichen.
Beispiele:
  rws g 00.jpg      rws g 21.jpg
  rws w 08.png      rws c kn.jpg
  rws p ps.jpg      classic h 01.png
  classic cl k.jpg
Mehrteilige Decknamen sind erlaubt, z. B. „golden dawn g 00.jpg“.
Decks werden anhand des Namens vor Farbe und Wert gruppiert.

Tarotfarben: g = Große Arkana; w = Wands/Stäbe; c = Cups/Kelche;
             s = Swords/Schwerter; p = Pentacles/Münzen.
Tarot: g 00–21; je kleine Farbe 01–10, p (oder ps), kn, q, k.
Französisch: h = Herz; d = Karo; s = Pik; cl = Kreuz;
              je 01–10, j, q, k.
Nur vollständige, passende Decks sind in der jeweiligen Spielart
spielbar. Andere Decks können in der Übersicht angezeigt werden.

4. KLONDIKE 52
--------------
• 52 französische Karten; sieben Spielspalten und vier Zielstapel.
• In den Spalten absteigend und mit wechselnder Farbe legen:
  beispielsweise schwarze 9 auf rote 10.
• Auf leere Spielspalten dürfen nur Könige bzw. Folgen mit König
  als oberster Karte gelegt werden.
• Zielstapel beginnen mit Ass und wachsen in derselben Farbe
  bis König.
• Wird die letzte offene Karte einer Spalte entfernt, wird die
  nächste verdeckte Karte aufgedeckt.
• Gewonnen, wenn alle vier Zielstapel 13 Karten enthalten.

5. TAROT 78 (EXPERIMENTELLE SPIELVARIANTE)
-----------------------------------------
• 78 Karten; acht Spielspalten, fünf Zielstapel.
• Vier Zielstapel für w, c, s und p: 01 bis 10, p/ps, kn, q, k.
• Fünfter Zielstapel G: Große Arkana von g 00 bis g 21.
• Kleine Arkana werden in den Spielspalten absteigend sortiert.
  Für die Farbwechselregel gelten w/c als rot und s/p als schwarz.
• Große Arkana dürfen absteigend auf jede Farbe gelegt werden:
  g 08 auf w 09, c 09, s 09, p 09 oder g 09.
• Umgekehrt dürfen kleine Arkana derzeit nicht auf g gelegt werden.
• Auf leere Spalten darf ein König (Wert 14) oder g 21.
• Auch gültig sortierte Kartenfolgen lassen sich gemeinsam bewegen.
• Gewonnen, wenn die vier kleinen Zielstapel je 14 Karten und
  der G-Zielstapel 22 Karten enthalten.

6. KARTENKÜRZEL / OVERLAY
-------------------------
Die Beschriftungen liegen unten rechts auf offenen Kartenbildern.
  w, c: weiße Schrift auf rotem Hintergrund
  s, p: weiße Schrift auf schwarzem Hintergrund
  g:    schwarze Schrift auf weißem Hintergrund
Beispiele: „w 8“, „c kn“, „g 21“.
Mit dem Kontrollkästchen „Kürzel“ jederzeit umschaltbar.

7. AKTUELLER ENTWICKLUNGSSTAND
-----------------------------
• Demo-Klondike und Tarot-78-Testspiel vorhanden.
• Eigene Bilddateien werden lokal eingelesen.
• Ein Bild-URL-Cache reduziert wiederholtes Erzeugen von Bildadressen;
  ein kurzes Neuzeichnen der Spielfläche kann trotzdem sichtbar sein.
• Keine Speicherung des Spielstands über das Schließen der Seite hinaus.
• Keine Drag-and-drop-Bedienung.
• Die Tarotregeln sind eine eigens entwickelte Testvariante und
  keine überlieferte Patience-Regel.
• Diese README beschreibt den derzeitigen Programmstand.
