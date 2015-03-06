#Simulationsbeschreibung
Die Simulationsbeschreibung erklären den Ablauf der Ant-Challenge SImulation.

##Inhaltsverzeichnis

* 1. Grundlagen
* 2. Bot Input
* 3. Bot Output


----


##1. Grundlagen
###1.1 Turns
Das Spiel besteht aus mehreren Runden (engl. Turns). Eine Runde besteht aus folgenden Schritten:\\

1. Senden der Spielinforamtionen (Kartenquadrate) an alle Spieler. D.h. jede KI bekommt die Sichtfelder der eigenen Ameisen übermittelt.\\
2. Der Server empfängt alle Spielzüge, die alle Spieler (KI) getätigt haben.\\
3. Der Server führt mit Hilfe der Empfangenen Spielzüge der Spieler die in Punkt Phasen beschriebenen Punkte aus.\\
4. Überprüfen der Bedingungen, die zum Ende des Spieles führen.\\

###1.2 Phases
Phasen (engl. phases):\\
Die verschiedenen Phasen werden nacheinander abgearbeitet. Die verschiedenen Phasen werden gleichzeitig für alle Ameisen ausgeführt.\\

1. move: Bewege alle Ameisen anhand der übermittelten Daten.\\
2. attack: Befinden sich "gegnerische" Ameisen im Kampfradius, werden diese Angegriffen.\\
3. raze hills: "zerstöre" gegnerischen hügel, falls sich eine gegnerische Ameise auf einem Hügel befindet.\\
4. gather food: Essen einsammeln\\
5. spawn food: Essen wird auf der Karte verteilt\\

Die Reihenfolge dieser Phase kann in manchen Situationen wichtig sein. So stirbt zum Beispiel eine Ameise bevor neben ihr ein Futter auftaucht das diese eingesammelt hätte.


##2. Bot Input
Die Simulation übergibt in der ersten Runde (turn 0) die folgenden Parameter als String an jede KI.

|"loadtime" ----- In Millisekunden. Ist die Zeit, die ein Bot bekommt sich "vorzubereiten" nachdem das "ready" Signal gekommen ist.\\"turntime" ----- In Millisekunden. Ist die Zeit, die eine KI für eine Turn hat.\\"rows" -------- Anzahl der Zeilen die eine Karte besitzt.\\"cols" --------- Anzahl der Spalten die eine Karte besitzt.\\"turns" -------- Maximale Anzahl von Runden (truns) eines Spieles.\\"viewradius2" -- Sichtradius einer Ameise in Quadraten.\\"attackradius2" - Kampfradius in Quadraten.\\"spawnradius2" - # food gathering radius squared (name is an unfortunate historical artifact)\\"player_seed"  -- # seed for random number generator, useful for reproducing games\\|

Zum Beispiel werden folgende Daten in der ersten Runde an jeden Spieler übermittelt:

|turn 0 \\loadtime 3000 \\turntime 1000 \\rows 20 \\cols 20 \\turns 500 \\viewradius2 55 \\attackradius2 5 \\spawnradius2 1 \\player_seed 42 \\ready \\|

Weitere Informationen zu der Übertragung der Daten von Simulation zu Bot:
* jede weitere Runde übergibt die Simulation die aktuelle turn (Rundennummer).\\
* jeder Ki, werden alle Sichtfelder der eigenen Ameisen übertragen.\\
* normales Land wird nie übergeben.\\
* befinden sich Wasserfelder im Sichtradius werden diese nur einmal übergeben, da Wasserfelder sich nicht ändern können.\\
* Futterfelder werden jedesmal übertragen, da sie verschwinden, sollten sie eingesammelt werden.\\
* Ameisenhügel werden auch jedesmal übertragen, werden sie zerstört, werden sie in den folgenden Runden nicht übertragen.\\
* sterben Ameisen in folge einer Kampfsituation, werden diese einmal im folgenden turn als tot angezeigt.\\

Mit folgenden Strings übermittelt die Simulation, der KI, die oben genannten Situationen:\\

|turn a - steht für die Runde a, die maximale Anzahl an Runden wir zu beginn mit dem Parameter "turns x" bekannt gegeben.\\f x y - steht für Essen (food) an den Koordinaten x y.\\w x y - steht für Wasser (water) an den Koordinaten x y.\\a x y z - steht für Ameise (ant) an den Koordinaten x y, des Spielers z.\\h x y z - steht für Ameisenhügel (hill) an den Koordinaten x y, des Spielers z.\\d x y z - steht für eine tote Ameise (dead) an den Koordinaten x y, des Spielers z.\\|

Ein Beispiel:\\

|turn 1 \\f 6 5 \\w 7 6 \\a 7 9 1 \\a 10 8 0 \\a 10 9 0 \\h 7 12 1 \\go \\|
##3. Bot Output
Die KI übermittelt ihre Spielzüge an die Simulation mittels folgendem String.\\

o x y direction - o steht für order (Befehl),x und y für die Koordinaten der Ameise und direction für die Richtung wohin die Ameise bewegt werden soll (North, East, South, West).\\

Ein Beispiel:

|go\\o 10 8 N\\o 10 9 N\\go|


