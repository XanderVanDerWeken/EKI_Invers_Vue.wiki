## Wie macht der Spieler einen Zug
Der Spieler soll einen Zug machen durch das Aufrufen des "/players/makeMove" Endpunktes mit den Daten des Zuges, dieser setzt das nextMove Attribut des aktiven Spielers. \
Der Game-Loop wartet auf ihn am Punkt wo die makeMove()-Methode des Spielers aufgerufen wird. \
Die makeMove Methode wartet drauf dass das nextMove Attribut nicht mehr null ist. \
Der Lese- und Schreibzugriff auf dieses Attribut muss synchronisiert stattfinden, damit es nicht zu ungültigen Aufrufen zwischen Main Thread und Game Thread führen kann.