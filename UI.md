Das UI wird umgesetzt mit VueJs3 und Typescript. VueJs ist ein Komponenten basiertes Frontend Framework, und so wurde das Spiele Interface auch in Komponenten eingeteilt.

## Header
Der Header ist statisch und beinhaltet eine Überschrift und eine Kurze Beschreibung des Projektes.

## Spielbrett
Die Hauptkomponente ist das Spielbrett, welches komplett dynamisch geladen wird, vom Server mit der aktuellen Spiellage. 

Die Knöpfe rund herum erlauben es dem Benutzer einen Spielzug auszuführen. Wenn der Knopf grün ist, ist der Zug gültig. Wenn der Knopf jedoch rot ist, ist der Zug ungültig und kann nicht ausgeführt werden.

## Statisitken
Dynamische Komponente, welche Statiskwerte anzeigt. Werte wie, welche Spieler dran ist und die aktuelle Punktelage.

## Control Panel
Steuerungseinheit um das Spiel zustarten und zurückzusetzen.

## Spielanleitung
Eine statische Komponente mit einer kurzen Spieleanleitung, mit einem Link zu nähreren Erklärungen.


![](./diagrams/invers_ui.jpg)