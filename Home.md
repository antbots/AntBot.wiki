#Projekt Ant Bots (AI Challenge Ants)  
  
Google veranstaltete im Herbst 2011 einen Programmierwettbewerb. In diesem Wettbewerb ging es darum, einen "Bot" (künstliche Intelligenz) zu programmieren, welcher eine Kolonie von Ameisen kontrolliert. Spieler mussten mit ihren Bots gegeneinander antreten um in einer Rangliste aufzusteigen.  
  
##Präsentation  
  
[Link zur Präsentation](https://github.com/antbots/AntBot/blob/master/TeamprojektAntBot.pptx?raw=true)  
  
# Inhaltsverzeichnis  
  
* 0. Motivation
* 1. Ziel der Projektarbeit
* 2. Spielbeschreibung
 * 2.1 Spielablauf
 * 2.2 Spielregeln
 * 2.3 Aufbau des Spielfelds
 * 2.4 Simulationsbeschreibung
* 3. Der Bot
 * 3.1 Funktionsweise
 * 3.2 Representation des Spielfeldes
* 4. Algorithmen
 * 4.1 Erkundung
 * 4.2 Futter sammeln
 * 4.3 Zur Angriffslinie laufen
 * 4.4 Hügel verteidigen
 * 4.5 Hügel angreifen
 * 4.6 Gruppieren von Ameisen
 * 4.7 Kämpfen
* 5. Hilfsmittel
 * 5.1 Erweiterter Visualizer von j-h-a
 * 5.2 Eigener Karteneditor
 * 5.3 Projekt einrichten
* 6. Ergebnisse
 * 6.1 Strategien und Taktiken
 * 6.2 Performance
 * 6.3 Verbesserungen
* 7. Teammitglieder

----

## 0. Motivation  
  
Künstliche Intelligenz ist ein großes und interessantes Gebiet. Die Anwendung bei Spielen ist, durch das Zusammenführen von Strategien und Taktiken, insbesondere spannend. Die Ideen dazu umzusetzen und sich gegen andere Spieler zu messen fügen dem hinzu. Die Ants AI Challenge von Google ist eine hervorragende Gelegenheit dafür sich in das Thema künstliche Intelligenz einzuarbeiten und sich damit auseinanderzusetzen.  


----


##  1. Ziel der Projektarbeit  
  
Das Ziel der Projektarbeit ist es einen Bot für die Ants AI Challenge in Java zu schreiben. Dieser soll Algorithmen verwenden die wir aus vergangenen Vorlesungen gelernt haben. Weitere fortgeschrittene  Algorithmen sollen gesucht werden, die bei Problemstellungen die Lösung bieten. Am Ende muss der Bot gegen andere Bots die an der AI Challenge teilgenommen haben antreten.  


----


## 2. Spielbeschreibung  
  
Ants ist ein rundenbasiertes Mehrspieler-Strategie-Spiel, das sich auf einer Fläche von Land, mit Wasser als Hindernisse und Lebensmittel die zufällig verteilt werden, abspielt. Jeder Spieler hat einen oder mehrere Hügel, die Ameisen hervorbringen. Das Ziel für die Spieler ist es soviele feindlichen Ameisenhügel wie möglich zu suchen und zerstören, während sie gleichzeitig ihre eigene Hügel verteidigen. Die Spieler müssen auch Futter sammlen, damit sie sich vermehren können. Sind Spielerhügel zerstört können diese keine Ameisen mehr hervorbingen.  
  
  
![Ants](https://github.com/antbots/AntBot/blob/master/pics/ants.png)  
  
Beispiel für den Aufbau einer Karte  
  
### 2.1 Spielablauf  
 
Jeder Spieler startet mit einem oder mehreren Hügeln auf einer Karte. Über diese Karte ist zufällig [wiki:Antbot#Futter Futter] verteilt. Zu beginn besitzt jeder Spieler eine Ameise. Die Aufgabe jedes Spielers besteht darin in jedem Zug für jede eigene Ameise anzugeben, in welche Richtung sich die Ameise bewegen soll. Kommt eine Ameise an einem Futter vorbei, wird dies eingesammelt und der Spieler bekommt eine weitere Ameise, die am Ameisenhügel startet.  
Treffen feindliche Ameisen aufeinander, werden sie automatisch in einen Kampf verwickelt. Es gibt verschiedene Kampfsituationen, die sich unterschiedliche auflösen.  
  
Ziel des Spieles ist es sich durch das Einsammeln von Futter zu vermehren und alle anderen Ameisenteams auszulöschen. Ist einer der Siegbedingungen erfüllt, ist das Spiel zu Ende.  
  
###  2.2 Spielregeln  
#### 2.2.1 Ameise  
![Ameise](https://github.com/antbots/AntBot/blob/master/pics/Ameise.jpg)  
  
* kann sich nach Norden, Osten, Süden, Westen bewegen oder stehen bleiben.  
* besitzt einen [[Sichtradius]] und einen Kampfradius, die Radien werden zum Spielstart vom Server an die KI übergeben.  
* alle Ameisen eines Teams werden gleichzeitig von dem jeweiligen Teambot kontrolliert.  
* Ameisen können andere Ameisen töten. Siehe dazu 2.2.5 Angriff.  
* können Futter einsammeln.  
  
  
#### 2.2.2 Futter   
![Essen](https://github.com/antbots/AntBot/blob/master/pics/Essen.jpg)  
  
* besitzt einen Sammelradius. Befindet sich eine Ameise in diesem Radius wird es von der Ameise aufgesammelt.  
* befinden sich zwei Ameisen in dem Sammelradius wird das Essen zerstört und niemand kann es einsammeln.  
* durch das Einsammeln von Futter kann eine Ameise des Teams aus dem Ameisenhügel "schlüpfen".  
* verschwindet nachdem es eingesammelt wurde.  
* Futter wird von der Simulation über die Zeit hinweg zufällig auf der Karte verteilt.  
  
#### 2.2.3 Hügel  
![Ameisenhügel](https://github.com/antbots/AntBot/blob/master/pics/Ameisenhuegel.jpg)  
  
* jeder Spieler besitzt, je nach Karte, einen oder mehrere Ameisenhügel.  
* aus Hügel kommen die eigenen Ameisen, wenn ein Futter eingesammelt wurde.  
* pro Spielzug kann nur eine Ameise aus dem Ameisenhügel schlüpfen.  
* befindet sich eine eigene Ameise auf dem eigenen Ameisenhügel und bewegt sich diese nicht weg von ihm, blockiert sie den Ausgang des Ameisenhügels und es können solange keine Ameisen herauskommen bis die Ameise vom Hügel herunter geht.  
* befindet sich eine feindliche Ameise auf einem eigenen Ameisenhügel wird dieser zerstört.  
  
#### 2.2.4 Wasser  
![Wasser](https://github.com/antbots/AntBot/blob/master/pics/Wasser.jpg)  
  
* Wasser ist ein Element, auf dem man sich nicht bewegen kann.  
* wird trotzdem versucht sich auf einem Wasserfeld zu bewegen, wird dieser Zug ignoriert und die Ameise bleibt für diesen Zug auf ihrem momentanen Feld stehen.  

#### 2.2.5 Angriff   
* Befinden sich Ameisen aus verschiedenen Teams in dem Angriffsradius voneinander, töten sie sich gegenseitig (manchmal).  
* wenn man in der Umgebung mehr Ameisen hat als der andere Spieler, sterben die eigenen Ameisen nicht (für gewöhnlich).  
* die Kampfauflösung ist lokal deterministisch. Das bedeutet das für die Auflösung nur die Ameisen in der Nähe relevant sind.  
* für eine genaue Erklärung der Kampfauflösung, bitte die Wiki-Seite für den [[Angriff]] lesen.  
  
#### 2.3.6 Spielende  
Das Spiel ist zu Ende wenn einer der folgenden Bedingungen erfüllt ist:
* Rundenlimit errreicht - der Spieler mit den meisten Ameisen gewinnt.  
* ein Spieler hat alle anderen Ameisenteams getötet - der Spieler der übrig bleibt gewinnt.   
* der Bot stürzt ab - das Spiel ist für den abgestüzten Bot verloren, für die andren Bots läuft es jedoch weiter.  
* Rundenlimitzeit ist überschritten - das Spiel ist für den Bot, der für die Runde zu viel Zeit braucht, verloren, für die andren Bots läuft es jedoch weiter.  
 
### 2.3 Aufbau des Spielfeldes 
 
Die Karte ist ein Gitter aus Quadraten, das sich an den Kanten umbricht. Das bedeutet: Läuft man über den oberen Rand der Karte hinaus erscheint man am unteren Rand wieder. Läuft man an einem seitlichen Rand hinaus, erscheint man wieder auf der anderen Seite. Jedes Quadrant besteht aus Wasser oder Land. Auf Land können sich Ameisen, Hügel oder Futter befinden. 
 
Die Menge der Quadrate die nicht im Sichtfeld von den eigenen Ameisen befinden wird auch Kriegsnebel (Fog of War) gennant.  
  
Die Karten sind in einem .map Format abgespeichert. Diese bestehen aus ASCII codierten Zeichen für das Spieldfeld, sowie Informationen über die Spieleranzahl, Reihengröße und Spaltengröße.  
  
|Karte    |
|---------|
|rows 5   |
|cols 5   |
|players 2|
|m .....  |
|m .a.0.  |
|m .....  |
|m .1.b.  |
|m.....   |  

Beispielkarte  
  
  
![Beispielkarte](https://github.com/antbots/AntBot/blob/master/pics/BeispielASCIIToPicture.jpg)  
  
Karte die von zuschauern gesehen wird  
  
  
|Legende                  |
|-------------------------|
|.   = land               |
|%   = water              |
|*   = food               |
|!   = dead ant or ants   |
|?   = unseen territory   |
|a-j = ant                |
|A-J = ant on its own hill|
|0-9 = hill               |
  
  
### 2.4 Simulationsbeschreibung  
Die Simulation ist ein in Phyton geschriebenes Programm welches In-und Ouput von allen beteiligten Bots behandelt und den Ablauf des Spiels realisiert. Die Kommunikation zwischen Simulation und Bot geschieht in beide Richtungen über String ausgaben.  
  
![Kommunikation zwischen Simulation und Bot](https://github.com/antbots/AntBot/blob/master/pics/kommunikation_simulation.png)  
  
Kommunikation zwischen Simulation und Bot  
  
Die Simulation überträgt dem Bot ausschließlich Karteninformationen. Dazu gehören Kartenquadrate sowie Informationen über Konfigurationsparameter. Der Bot hingegen teilt der Simulation nur Informationen über die Bewegungen der eignen Ameisen mit.  
  
Zum Beginn eines Spiels sieht der Bot nicht die ganze Karte sondern nur die Kartenquadrate, die in dem Sichtradius der Ameisen sind. Der Bot kann sich merken welche Quadrate sich wo befinden. Jedoch werden nur die Kartenquadrate dem Bot von der Simulation übertragen die sich im Sichtfeld der Ameisen befinden.  
  
Die Realiserung einer Runde ( Turn ), welche Phasen in dieser durchlaufen werden und mehr Informationen über den Bot In-und Ouput befinden sie sich auf der Wiki-Seite der  [[Simulationsbeschreibung]].  
  
----
  
##  3. Der Bot  

Der Bot ist ein in Java geschriebenes Programm. Er kontrolliert alle Ameisen unseres Teams gleichzeitig und kennt somit auch alles was sich in deren Sichtradien befindet. Der Bot wird von der Simulation ausgeführt. Damit dies funktioniert werden alle Java Klassen in eine Jar-Datei gepackt und der Simulation beim Start übergeben.  
  
###  3.1 Funktionsweise  
Der Bot ist wie ein Agentensystem aufgebaut. Die Ameisen sind in diesem System die Agenten, die Zustände haben. Je nach Situation des Spielfelds verändern die Ameisen ihre Zustände und damit ihr Verhalten. Eine globale Kontrollinstanz organisiert am Anfang einer Runde das Spielfeld, indem Datenstrukturen mit Informationen über Futter, gegnerische Ameisen, etc. angelegt werden. Die Logik der Ameisen und deren Bewegungsausführung wird nach der Kontrollinstanz ausgeführt. Die Logik greift dabei auf Informationen auf die angelegten Datenstrukturen zu, um das Verhalten der Ameisen zu entscheiden und den Verarbeitungsablauf der Zustände zu beeinflussen.  
  
Die Agenten besitzen die folgende Eigenschaften eines Software-Agents:  
 * Autonom – das Programm arbeitet unabhängig von Benutzereingriffen.  
 * Kommunikativ - das Programm teilt seine Zustände als Wirkung auf eine Umgebung dieser mit.  
 * Reaktiv – das Programm reagiert auf Änderungen der Umgebung.  
  
Programmausschnitt des Bots:  

    doTurn() {
		organizeGameObjects();

		foreach(Ant a){
			a.doLogic();
			a.move();
		}
    }

Die Zustände der Ameisen werden mit dem [[StatePattern]] realisiert. Insgesammt gibt es 7 [[Zustände]] die unter den folgenden Links nachgelesen werden können:  

* Initial Zustand  
* Futter sammeln  
* Erkunden  
* Angreifen  
* Zu Angriffslinie laufen  
* Verteidigen Verteidigen  
* Gegnerischer Hügel angreifen  

### 3.2 Representation des Spielfelds  
Das Spielfeld wird als 2D-Array repräsentiert, wobei jedes Element (x,y) des Arrays ein Objekt ist in dem die Eigenschaften, des Kartenquadranten (x,y) aus der Simulation, erhalten sind. Der Bot aktualisiert bei jeder neuen Runde jede Position (x,y) in dem Array die von der Simulation übergeben werden. Die alten Positionen bleiben erhalten.  

Zu Beginn sind alle Felder Unbekannt.  
  
----
  
## 4. Algorithmen  
  
### 4.1 Erkundung  
  
Ein teilgebiet der Künstlichen Intelligenz beschäftigt sich mit dem erkunden unbekannter Gebiete und dem Karten erstellen.  

Bei diesem Spiel ist zum Start des Spieles die Karte auch unbekannt. Es sind lediglich die Länge und die Breite der Karte bekannt. Unsere KI weist hierfür jeder Kachel der Karte den Zustand „unknown“ zu. Der Zustand der Kacheln wird während des Spielverlaufes geupdated. Der KI werden jeder Runde alle Sichtfelder der eigenen Ameisen übergeben. Mit diesen Informationen wird die Karte nach und nach aufgebaut und die Zustände der Kacheln in der Karte geändert.  
Eine Kachel hat dabei eine x und y Koordinate. Sie hat den initial Zustand "unknown" und kann folgende Zustände annehmen:  

•	Land (Land)  
•	Water (Wasser)  
•	Enemy Hill (gegnerischer Ameisenhügel)  
•	Hill (eigener Ameisenhügel)  
•	My Ant (eigene Ameise)  
•	Enemy Ant (gegnerische Ameise)  
•	Food (Futter)  
  
Die Ameisen sollen sich dann in die Richtung bewegen, in der es Kacheln auf der Karte gibt, die noch den Zustand "unknown" besitzen.  
Dafür wird für jede Ameise im explorations Zustand alle Kacheln auf der Karte, die sich im Sichtradius + 2 befinden ermittelt. Die Kacheln im Sichtradius sind alle bekannt, da sie ja gesehen werden.  
Nun bildet man die Differenzmenge von den Kacheln im (Sichtradius + 2) (Menge B - Kacheln die sich innerhalb der gelben Linie befinden) und den Kacheln im Sichtradius (Menge A - Kacheln die sich innerhalb der schwarzen Linie befinden). Aus diesen Kacheln wird nun zufällig ein Kachel ausgewählt, die den Zustand "unknown" besitzt. 
Sollte eine Ameise im Zustand Exploration sein, aber keine Kachel mit dem Zustand "unknown" gefunden wurde (nach dem Bilden der Differenzmenge), wüsste die Ameise nicht wohin sie sich hin bewegen soll.  
Hiefür besitzt jedes Kachel in der Map einen "Zeitstempel" wann die jeweilge Kachel zuletzt besucht wurde. Da dies ein Rundenbasiertes Spiel ist, wird die Rundennummer als Zeitstempel verwendet. Die Rundennummer wird jede Runde von der Simulation an den Bot übegeben. In der Map wird allen Kacheln im Sichtradius einer Ameise die aktuelle Rundennummer als Zeitstempel zugewiesen.  
  
Gibt es beim bilden der Differenzmenge Kacheln mit dem Zustand "unknown" wird aus allen Kacheln mit diesem Zustand zufällig eines ausgewählt, dass wie später beschrieben für die Exploration verwendet wird. Befindet sich in der Differenzmenge keine Kachel mit dem Zustand "unknown" wird zufällig eine Kachel allen Kacheln mit dem spätesten Zeitstempel ( kleinste Rundennummer ) ausgewählt.  
  
Auf diese Kachel bewegt sich die Ameise zu, solange sie sich im Zustand Exploration befindet und die ausgewählte Kachel im Zustand "unknown" ist.  
Damit die Ameise sich auf die Kachel hinzubewegt wird der kürzeste Weg mittels [wiki:Antbot/Astern A*-Algorithmus] ermittelt. Weist die Kachel, auf die sich die Ameise zubewegt nicht mehr den Zustand "unknown" auf, wird wieder wie oben beschrieben eine neue Kachel ausgewählt, auf die sie sich zubewegen soll. Dies wird solange wiederholt, bis die Ameise ihren Zustand wechselt.  
  
![Exploration](https://github.com/antbots/AntBot/blob/master/pics/ExplorationExample.jpg)  
  
Beispiel für das Ermitteln der Kachel für die Exploration  
  
Orange sind Kacheln im aktuelle Sichtfeld und bilden die Menge A. Die Orange und Hellgrauen Kacheln liegen im Sichtradius + 2 und die bilden Menge B. Die Hellgrauen Kacheln stellen das Ergebnis der Differenzmenge dar und bilden nun die Menge aus der die Kachel mit dem Zustand "unknown" ermittelt werden oder die Kachel mit dem geringsten Zeitstempel (Rundennummer).  
  
Pseudocode:

	Tile tileToExplore() {
		position = getPositionOf(ant);

		Menge a = getAllTilesArroundPosition(position, sichtradius + 2);
		Menge b = getAllTilesArroundPosition(position, sichtradius);

		Menge<TilesToGo> t = getUnknownTiles(b/a);
		Tile tileToExplore;
		if(t.size != 0 ) {
			tileToExplore= getRandomTile(t);
		} else {
			t = getTilesWithLowestTimeStamp(b/a);
			tileToExplore= getRandomTile(t);
		}
		return tileToExplore;
	}
  
Die Anzahl an Ameisen, die sich im Zustand Erkunden befinden können ist von der eigenen Gesamtanzahl an Ameisen abhängig.  
Wie die Anzahl an Ameisen die sich im Zustand Erkunden befinden können wird mit folgender Formel in Pseudocode beschrieben berechnet:  

	int getNumbersOfAntsWhichCanBeInExplorationState() {
		return (int) (numberOfOwnAnts * 0.25) + 10;
	}

Die + 10 ist dafür da, dasss es immer möglich ist das sich 10 Ameisen im Zustand "Erkunden" befinden können.  


![Erkundung](https://github.com/antbots/AntBot/blob/master/pics/ErkundungsAmeisenDiagramm.jpg)  
  
Anzahl an Ameisen die sich im Zustand erkunden befinden können in Abhängigkeit der Anzahl von eigenen Ameisen.  
  
Hier sind zwei verschiedene Spielphasen des Spieles zu sehen. Erstens im sehr frühen Spiel und zweitens in den letzten Runden es ist gut zu sehen, wie die Karte erkundet wird.  

![Exploration am Anfang](https://github.com/antbots/AntBot/blob/master/pics/ExplorationEarlyGame.jpg)  
  
Karte im frühen Spiel  
  
![Exploration am Ende](https://github.com/antbots/AntBot/blob/master/pics/ExplorationLastRounds.jpg)  
  
Karte im späten Spiel  
  
Als Textausgabe würde die Exploration wie folgt aussehen, wobei die durchgezogenen Linie noch nicht erforschtes Gebiet darstellen, der Rest kann der Legende vom Punkt 2.3 Aufbau des Spielfelds entnommen werden.  
  
1. Kleine Karte  

![Kleine Karte zu Begin](https://github.com/antbots/AntBot/blob/master/pics/KleineKarteZuBeginnDesSpieles.jpg)  
  
Karte im frühen Spiel  
  
![Kleine Karte mitte des Spiels](https://github.com/antbots/AntBot/blob/master/pics/KleineKarteMitteDesSpieles.jpg)  
  
Karte im mitten im Spiel  
  
![Kleine Karte ende des Spiels](https://github.com/antbots/AntBot/blob/master/pics/KleineKarteEndeDesSpieles.jpg)  
  
Karte im späten Spiel  
  
2. Weitläufige Karte  
  
![Weitläufige Karte am Anfang](https://github.com/antbots/AntBot/blob/master/pics/WeitlaeufigeKarteErkundetCaRunde1.jpg)  
  
Karte im frühen Spiel  
  
![Weitläufige Karte mitte des Spiels](https://github.com/antbots/AntBot/blob/master/pics/WeitlaeufigeKarteErkundetCaRunde100.jpg)  
  
Karte im mitten im Spiel  
  
![Weitläufige Karte ende des Spiels](https://github.com/antbots/AntBot/blob/master/pics/WeitlaeufigeKarteErkundetCaRundeGegenKurzVorSieg.jpg)  
  
Karte im späten Spiel  
  
###  4.2 Futter sammeln  
  
Das Einsammel des Futters ist neben dem Kampf mit anderen Ameisen das wichtigste Spielgeschehen. Durch das Einsammeln eines Futters wird die eigene Ameisenpopulation erhöht. Ein eingesammeltes Futter entspricht hierbei einer neu erscheinenden Ameise auf einem eigenen Ameisenhügel. Zu beginn jeder Spielrunde wird der Food-Manager hierfür aufgerufen. Dieser besitzt die Aufgabe, das Futter so einsammeln zu lassen, dass es immer von Ameisen eingesammelt wird, die den kürzesten Weg zu diesem Futter haben.  
Hierfür wird für jede Ameise ermittelt welches Futter sich in ihrem Sichtradius befindet. Zu den im Sichtradius gefundenen Futtern wird mittels 
[wiki:Antbot/Astern A*-Algorithmus] dessen Distanz zueinander ermittelt. In einem dafür vorgesehenen Objekt wir die Position des Futters sowie die der Ameise und die Distanz zwischen Futter und Ameise abgespeichert. Diese Objekte werden in einer Liste verwaltet. Wurden zu allen Ameisen und deren Futter im Sichtradius die Distanz ermittelt wird mit dem nächsten Schritt fortgefahren.  
Aus dieser Liste werden nun die Objekte genommen, die die kürzeste Ameisen - Futter Distanz aufweißt. Hat hierbei eine Ameise zu zwei Futtern den kürzesten Weg bewegt sie sich zu dem mit der kürzesten Distanz. Für das andere Futter wird dann die Ameise ausgewählt, die die nächstbeste (nächste geringere) Distanz ausweißt.  
Die Ameisen, die ausgewählt wurden werden nun markiert als Futtersammelnd. Dies ist ein Teil der if-Auswertung damit eine Ameise ihren Zustand wechselt.  
  
Als Beispiel dient folgende Tabelle:  
 - Ameise "A" sieht das Futter "X" und hat eine Distanz von 3 und das Futter "Y" mit der Distanz von 5.  
 - Ameise "B" sieht das Futter "X" und hat eine Distanz von 8 und das Futter "Y" mit der Distanz von 6.  
 - Ameise "C" sieht das Futter "Z" und hat eine Distanz von 2.  
  
|Ameise/Futter| X | Y | Z |
|-------------|---|---|---|
| A           | 3 | 5 | - |
| B           | 8 | 6 | - |
| C           | - | - | 2 |  
  
Für das Futter "X" wird Ameise "A" ausgewählt, weil sie die kürzeste Distanz zu diesem Futter hat.  
  
Für das Futter "Y" hat eigentlich Ameise "A" die kürzeste Distanz, sie wurde aber schon einem anderen Futter zugeteilt und steht somit nicht zur Verfügung. Die nächste Ameise, mit der kürzesten Distanz ist dann Ameise "B".  
  
Das Fütter "Z" wird von Ameise "C" eingesammelt.  
  
Pseudocode der das zuteilen von Ameise zu Futter vornimmt:  

	getAntToCollectFood() {
		List antToFoodL
		forech(ant in myAnts) {
			List foodL = findFoodInViewRadiusOfAnt(ant);
			if foodL.isEmpty 
				continue;
	
			forech(food in foodL) {
				int distance = A*(ant.Position, food.Position)
				if(distance <= X) {// damit nicht zu Futter gelaufen wird, dass sich hinter Wasser befindet, aber trozdem im Sichtfeld liegt
					save(ant,food,distance) in antToFoodL;
				}
			}
		}

		List finalOrder

		sortObjektsAscendingDistance(antToFoodL);
		foreach (order in antToFoodL) {
			if(!finalOrder.contains(order.getAnt()) {
	    			finalOrder.add(order);
			}
		}
		return finalOrder;
	}
  
Das grundlegene Problem beim zuteilen von Ameise zum Futter, das sie sammeln soll ist, folgendes:  
Wird über die eigene Ameisenmenge iterriert um zu ermittelt welches Futter sich am nächsten bei ihr befindet, kann es auftreten, das ein Futter einer Ameise zugewisen wird obwohl sich eine andere Ameise viel näher am Futter befindet. Die nähere Ameise soll natürlich auch das Futter einsammeln, so müsste für die vorherige Ameise ein neues Ziel ausgewählt werden, usw..  
Durch das verwenden der [[Breitensuche]] vom Futter aus und abbrechen beim finden der ersten Ameise, die sich nicht im Zustand Futter sammeln ist, kann folgendes Problem auftreten.  
Es wird eine Ameise gefunden, die eine größere Distanz zu dem Futter hat als eine andere Ameise die eine geringere Distanz zum jeweiligen Futter hat, diese aber schon im Zustand Futter sammeln ist und daher von der [wiki:Antbot/Breitensuche Breitensuche] ignoriert wird. Somit würden mehrere Runden verstreichen bis das Futter eingesammelt wird.  
Ein weiterer Nachteil der [[Breitensuche]] ist, das sie eine „schlechte“ Laufzeit hat. Zusätzlich durchläuft die [[Breitensuche]], die Karte "ungeiengnet". Da die Karte ein Manhattan Graph ist, besucht die [[Breitensuche]] die Knoten (Kacheln) Rautenförmig, dies entspricht nicht dem Sichtradius einer Ameise. Um dies zu vermeiden müsste aus dem Sichtfeld ein eigener Graph extrahiert werden um auf diesem die [[Breitensuche]] anzuwenden. Das extrahieren und aufbauen dieses Graphen ist zu Laufzeitintensiv und wird daher auch nicht weiter als Lösungsweg verfolgt.  
  
### 4.3 Zu Angriffslinie laufen  
  
Mit Angriffslinie ist hier eine Linie mit Abstand X um die gegnerischen Ameisen herum gemeint, zu der die eigenen Ameisen laufen sollen. Um somit die eigene Ameisen in die Richtung zu bewegen, in der sich die gegnerischen Ameisen befinden. Hierbei muss speziell auf die Spielsituation mit mehreren eigenen Hügeln geachtet werden. Sollte es mehrere eigene Hügel geben, darf folgendes Szenario nicht eintritt.  
  
![Angriffslinie](https://github.com/antbots/AntBot/blob/master/pics/Angriffslinie.jpg)  
  
**Angriffslinie**  
  
![Boarder Problem](https://github.com/antbots/AntBot/blob/master/pics/BoarderProblem.jpg)  
  
**Bildung von Areas**  
  
Die Ameisen sollen sich zu der jeweiligen Angriffslinie fortbewegen, die sich am "nächsten" bei ihnen befindet. Da es Laufzeittechnisch nicht sinnvoll ist, zu jeder Kachel die Distanz zu berechnen und daraus diejenige herrauszusuchen, die die geringste Distanz zur Ameisen aufweißt, werden sogenannte Areas (Gebiete) gebildet.  
  
Eine Area besteht im kleinsten Fall aus allen Kacheln, die sich im Sichtradius + 2 um eine eigene Ameise befinden.
Überschneiden sich nun zwei eigene Areas, d.h. eine Kachel befindet sich in zwei Areas, werden diese Areas "gemergt" und es entsteht eine größere Area, diese besteht aus allen Kacheln im Sichtradius + 2 dieser beiden eigenen Ameisen. Der "mergen" Vorgang wird solange rekursiv ausgeführt, bis es keine Kacheln mehr gibt, die sich in zwei unterschiedlichen Areas befinden.  
  
![Area](https://github.com/antbots/AntBot/blob/master/pics/Area.jpg)  
  
**Bildung von Areas**  
  
Pseudocode zum erstellen von Areas:

	List<Set<Tile>> buildArea() {
		List<Set<Tile>> areas = new LinkedList<Set<Tile>>();
		foreach(ant of myAnts) {
			Set<Tile> tilesInRadius = getTilesInRadiusOfAnt(ant, viewRadius + 4);
			areas.add(tilesInRadius);
		}
		merge(areas);
		return areas;
	}

	merge(areas) {
        	foreach ( area in areas) {
                	foreach (areaTwo in areas) {
                        	if (areaTwo != area) {
                                	init new collection tmp with areaTwo;
                                	tmp.retain(area);

                                	if (tmp.size != 0) {
                                        	insert areaTwo in area;;
                                        	areas.remove(areaTwo);
                                        	merge(areas);
                                        	return;
                                	}
                        	}
                	}
        	}
	}
  
Befinden sich in einer Area gegnerische Ameisen, wird um diese gegnerischen Ameisen eine Angriffslinie gebildet, auf diese sich X Ameisen, die sich in dieser Area befinden darauf zubewegen sollen. Mit dem Area bilden und das nur die Ameisen auf die Angriffslinie zulaufen, die sich auch in der dazugehörigen Area befinden wird verhindert, dass sich eigene Ameisen über eine zu große Distanz fortbewegen und nicht zu einer Angriffslinie, die sich von der Distanz her viel weiter weg befindet zubewegt.  
  
Das Erstellen der Angriffslinie ist zum Teil ähnlich wie das Erstellen der Areas. Es werden alle Kacheln die im Sichtradius / 2 um die sichtbaren gegnerischen Ameisen liegen in jeweils einer Menge abgespeichert. Aus diesen Kacheln werden wiederum Areas für die gegnerischen Ameisen gebildet. Im nächsten Schritt wird über alle Mengen iterriert. Die Kacheln, die mindestens einen Nachbarn haben, der sich nicht in der eigenen Menge befindet wird in einer Ergebnismenge abgespeichert. Die Kacheln in der Ergebnismenge bilden die Angriffslinie. Anschließend wird geprüft in welcher Area sich die Kacheln der Angriffslinie befinden und die jeweiligen Angriffslinien zu den Areas gemapt. Befindet sich eine Ameise im Zustand "goToBoarder" wird geprüft in welcher Area sich die Ameise befindet, um dann eine Zufällig ausgewählte Kachel aus der dazugehörigen Angriffslinie herrauszufinden auf die sich die Ameise zu bewegen soll.  
  
Pseudocode für das Bilden der Boarders:  
  
	buildBoarder() {
		List<Set<Tile>> areas;

		foreach(enemyAnt of enemyAnts) {
			Set<Tile> tilesInRadius = getTilesInRadiusOfAnt(ant, viewRadius / 2);
			areas.add(tilesInRadius);
		}
		merge(areas);

		List<Boarder> = boarders;
		foreach(area in areas) {
			List<Tile> boarder;
			foreach(tile in areas) {
				foreach(neigbour of getMovableNeigbours(tile)) {
					if(!area.contains(neighbour)) {
						boarder.add(neighbour);
					}
				}
				boarders.add(boarder);
			}
		}
		return boarders;
	}

	merge(areas){
        	foreach ( area in areas) {
                	foreach ( areasTwo in areas) {
                        	if (areasTwo != areas) {
                                	init new collection tmp with areasTwo;
                                	tmp.retain(area);

                                	if (tmp.size != 0) {
                                        	insert areasTwo in areas;;
                                        	areas.remove(areasTwo);
                                        	merge(areas);
                                        	return;
                                	}
                        	}
                	}
        	}
	}
  
### 4.4 Hügel verteidigen  

Sehr wichtig für den Spielverlauf ist das Verteidigen des eigenen Ameisenhügels, da wenn alle eigenen Ameisenhügel vernichtet worden sind ist das Spiel für einen zu Ende und man hat Verloren. Eine Art Verteidigung mit Ameisen zum eigenen Hügel zurückrufen war eine lange Diskussion. Wir haben uns für eine Simple Art entschieden. Es wird je nach Anzahl der eigenen Ameisen, Ameisen zur Verteidigung abgestellt. Diese dienen dazu, damit gegnerische Ameisen nicht einfach auf den eigenen Hügel laufen und ihn somit zerstören.  
Eine Verteidigungsstrategie mit dem Zurückrufen von eigenen Ameisen zur Unterstützung macht in diesem Fall keinen Sinn, da dann das kontrollieren der Karte teilweiße aufgegeben werden muss und somit ein großer Nachteil für einen selbst entsteht. Da somit selbst somit weniger Futter gesammelt wird und das kontrollierte Gebiet unter gegnerische Kontrolle fällt und sie somit mehr Futter sammeln würden und somit eine größere Ameisenpopulation besitzten.  
  
Der Algorithmus:  
Eine Ameise, die sich auf dem Ameisenhügel und im Initial Zustand befindet. Kommt nur zur Verteidigung in Frage. Die Anzahl an verteidigenden Ameisen ist wie zuvor genannt abhängig von der eigenen Anzahl an Ameisen und ist pro Hügel auf vier Ameisen begrenzt. Diese werden nach und nach eine Kachel im Nordosten, Südosten, Südwesten und Ostwesten abgestellt.  
  
![Verteidigen](https://github.com/antbots/AntBot/blob/master/pics/Verteidigen.jpg)  
  
Ameisen bewachen den eigenen Hügel  
  
![Verteidigung Diagramm](https://github.com/antbots/AntBot/blob/master/pics/VerteidigungDiagramm.jpg)  
  
Anzahl an Ameisen die sich im Zustand Verteidigen befinden können in Abhängigkeit der Anzahl an eigenen Ameisen.  
  
Pseudocode zum abstellen von eigenen Ameisen zum Verteidigen:  
  
	foreach(hill of myHills) {
        	if(Tile in northeast have no defence Ant) {
                	ant on hill go to northeast;
        	}
        	if(Tile in southeast have no defence Ant) {
                	ant on hill go to southeast ;
        	}
        	if(Tile in southwest have no defence Ant) {
                	ant on hill go to southwest ;
        	}
        	if(Tile in eastwest have no defence Ant) {
                	ant on hill go to eastwest ;
        	}
	}
  
### 4.5 Hügel angreifen  
  
Das Hügel angreifen ist ein wichtiger Teil, der zum Gewinnen des Spieles führt. Hierfür werden die [[Breitensuche]], der [[Astern]] sowie die [[Manhattan-Distanz]] verwendet.  
Um einen Hügel "anzugreifen" muss sich eine eigene Ameise auf dem gegnerischen Ameisenhügel befinden. Um eine eigene Ameiese auszuwählen, die sich auf den gegnerischen Ameisenhügel bewegen soll werden folgende Schritte durchlaufen.  
  
Kommt ein gegnerischer Ameisenhügel in das Sichtfeld einer eigenen Ameise wird eine [[Breitensuche]] mit dem gegnerischen Ameisenhügel als Startknoten gestartet. Die [[Breitensuche]] ist auf Pfadkosten von 15 beschränkt, d.h. Es werden nur die Kacheln beachtet, die in kleiner gleich 15 Schritte erreichbar sind. Die [[Breitensuche]] gibt alle eigenen gefundenen Ameisen zurück, die sich auf Kacheln befinden, die mit Pfadkosten 15 erreichbar sind.
Eine zweite [[Breitensuche]], die ebenfalls den Startpunkt und auf Kacheln mit Pfadkosten von 15 beschränkt ist. Die [wiki:Antbot/Breitensuche Breitensuche] bricht ab wenn eine gegnerische Ameise gefunden wurde und liefert diese zurück. Sollte keine gegnerische Ameise gefunden werden liefert die [[Breitensuche]] nichts zurück.  
Mit Hilfe der [[Manhattan-Distanz]] wird die Distanz von der gefundenen gegnerischer Ameise zum Ameisenhügel und die Distanzvon der eigenen gefundenen Ameise zum gegnerischen Ameisenhügel berechnet. Ist die Distanz der eigenen Ameise zum Ameisenhügel geringer als die Distanz der gegnerischen Ameise zum Ameisenhügel wird die eigene Ameise markiert um damit die Bedingung zum Wechsel in den Zustand "Hügel angreifen" zu setzen. Wird keine gegnerische Ameise gefunden, ist dies wie die Distanz der gegnerischen Ameise zu dem Ameisenhügel gleich Null. Mittels [[Astern]] wird die Route zum gegnerischen Ameisenhügel berechnet. Die gegnerischen Ameisenhügel werden jede Runde übertragen, wenn sie sich im Sichradius befinden, da es auf Merhspielerkarten vorkommen kann, dass ein Gegner den Ameisenhügel zerstört und dies der eigene Bot sonst nicht mitbekommen würde.  
Deshalb wird dieser Algorithmus jedesmal ausgeführt, sollte sich ein gegnerischer Ameisenhügel im Sichtfeld einer eigenen Ameise befinden.  
  
![Ameisenhügel angreifen](https://github.com/antbots/AntBot/blob/master/pics/AmeisenhuegelAngreifen.jpg)  
  
Gegnerischen Ameisenhügel angreifen  
  
Die [[Manhattan-Distanz]] von der blauen Ameise zum Ameisenhügel beträgt zwei und die [[Manhattan-Distanz]] von der gelben Ameise zum Ameisenhügel beträgt vier. Da zwei kleiner vier ist, bewegt sich die blaue Ameise auf den gegnerischen Ameisenhügel zu.  
  
Pseudocode für den angriff auf gegnerische Ameisenhügel:  
  
	Ant enemyAnt;
	List foundedOwnAnts;

	foreach( enemyHill of enemyHills) {
		foundedOwnAnts= ExtendedBSF(enemyHill , myAnts, 15,false);
		enemyAnt = ExtendedBSF(enemyHill, enemyAnts, 15,true);

		if(enemyAnt == null) {
			mark All own Ants to attack enemy Hill;
			break;
		} else {
			foreach(ownAnt of foundedOwnAnts) {
				if(ManhattandistanzBeTween(enemyAnt,enemyHill) < ManhattandistanzBeTween(ownAnt, enemyHill) {
					mark Ant to switch State;
				}
			}
		}
	}
  
### 4.6 Gruppieren von Ameisen  
  
Um einen Kampf zu gewinnen ist es sinnvoll in einer Gruppe von eigenen Ameisen gegen gegnerische Ameisen zu kämpfen. Der Kampf an sich wird mittels [[AlphaBeta]] ausgerichtet. Diesem werden eine oder mehrere eigene Ameisen sowie eine oder mehrere gegnerische Ameisen übergeben. Das Bilden dieser Gruppen wird wie folgt realisiert.  
Diejenigen eigenen Ameisen, die eine gegnerische Ameise im Angriffsradius + 2 ( mit der grünen Linie markiert ) haben werden als „gefährdet“ markiert und abgespeichert, welche gegnerischen Ameisen sich im jeweiligen Radius befinden.  
Im darauffolgenden Schritt wird geschaut, welche eigenen Ameisen durch gleiche gegnerische Ameisen gefährdert werden. Diese werden dann jeweils in eine Gruppe zusammengefügt, die Anzahl der Ameisen, die gegeneinander Kämpfen werden auf drei pro Gruppe begrenzt, Grund dafür ist der [[AlphaBeta]] Algorithmus, da die Laufzeit bei steigender Ameisen Anzahl immer schlechter wird. Es gibt somit Gruppen die aus 1 – 3 eigenen Ameisen bestehen und gegen Gruppen aus 1 -3 gegnerischen Ameisen kämpfen.  
Ist es möglich werden auch eigene Ameisen zu Hilfe gerufen. Das bedeutet, ist eine Ameise bedroht, wird diese sofort für den Kampf ausgewählt. Befindet sie sich nach dem "merge Vorgang" in einer Gruppe, die keine 3 eigenen Ameisen beinhaltet wird „Verstärkung“ gerufen. Dies läuft wie folgt ab, befinden sich eigene Ameisen im Sichtfeld der bedrohten Ameise und sind selbst nicht bedroht, wird die Angriffsgruppe mit diesen eigenen Ameisen befüllt, bis sich maximal drei Ameisen in ihr befinden.  
Sind diese Schritte alle durchlaufen werden die Kombinationen von eigenen und gegnerischen Ameisen Gruppen dem [[AlphaBeta]] Algorithmus übergeben.  
  
![Gruppenbildung](https://github.com/antbots/AntBot/blob/master/pics/gruppenbildung.png)  
  
Gruppenbildung  
  
![Hilferufen](https://github.com/antbots/AntBot/blob/master/pics/Hilferufen.jpg)  
  
Hilferuf einer Ameise wenn sie bedroht wird.  
  
Pseudocode zum Bilden der Gruppen:  
  
	Map<Set<Ant>, Set<Ant>> buildGroups() {
		Map<Set<Ant> ownAnts, Set<Ant> enemyAntsInRange> map;

		foreach(ant of myDangerdAnts) {
			map.put(ant, enemyAntsInRangeOfAnt);
		}
		merge();
		helpAnts();
		return map;
	}

	merge() {
		foreach(entry of map) {
			foreach(entryOne of map) {
				if(entry != entryOne) {
					if(entry.getEnemyAnts.containsAAnt(entry.getEnemyAnts)) {
						if(entry.getOwnAnts().size() < GROUPSIZE || entry.getEnemyAnts().size() < GROUPSIZE) {
							entry.getAnt().addAll(entryOne.getAnt());
							entry.getEnemyAnts().addAll(entryOne.getEnemyAnts));
							entry.remove(entryOne);
							merge();
						}
						return;
					}
				}
			}
		}
	}

	helpAnts(){
		foreach(entry of map) {

			while(entry.getOwnAnts().size() < GROUPSIZE) {
				foreach(ant of entry.getOwnAnts()) {
					List helperAnts = getAntsInViewRadiusNotDangered(ant);
					Ant helperAnt = helperAnts.getAnt();
					entry.getOwnAnts.add(helperAnt);
				}
			}
		}				
	}
  
### 4.7 Kämpfen  
  
Das Ziel des Spiels ist es die gegnerischen Ameisenteams zu eliminieren. Der beste Weg das zu erzielen ist es bei Kämpfen keine Verluste zu erleiden. Daher ist ein Algorithmus notwendig der den besten nächsten Zug berechnet, um möglichst viele eigene Ameisen am Leben zu erhalten. Da die Positionen der Ameisen und deren Angriffsradien eine Rolle spielen und nicht nur einfach die Mehrheit der Ameisen in einer Umgebung den Kampf bestimmt, muss dies ein Algorithmus wie z.B. der minMax Algorithmus sein. Der minMax Algorithmus der in der [[AlphaBeta]] Variante sehr performant ist, ist jedoch nur auf zwei Spieler ausgelegt. Daher wurde der [[Max^n]] Algorithmus der für Mehrspieler konzipiert wurde implementiert und getestet.  
Die Laufzeit des [[Max^n]] Algorithmus ist jedoch um einiges schlechter als der [[AlphaBeta]] Algorithmus und die Kämpfe finden hauptsächlich zwischen zwei Teams statt. Aus diesen Gründen lohnt sich die Verwendung des [[Max^n]] nicht. In unserem finalen Bot haben wir den [[AlphaBeta]] Algorithmus verwendet.  
Die Funktionsweise des [[Max^n]] Algorithmus kann auf dieser Wiki-Seite und die des [[AlphaBeta]] Algorithmus auf dieser Wiki-Seite nachgelesen werden.  
  
----
  
## 5. Hilfsmittel  
  
### 5.1 Erweiterter Visualizer von j-h-a  
  
Der Visualizer  von j-h-a ist ein Branch von dem Ant-Simulationprogramm. In diesem wurde der Visualizer, der das Spiel beim Durchführen der Runden anzeigt, modifiziert. Der Visualizer ist in Javascript geschrieben und kann daher auch im Webbrowser angezeigt werden.  
  
Zu den neuen Elementen die hinzugefügt wurden gehören Zeichenfunktion, die in dem Bot aufgerufen werden können. Die Funktionen zeichnen Linien, Kreise, Pfeile etc. auf das Spielfeld. Es ist auch möglich Farben im RGB-Raum selbst auszuwählen und die Zeichnungen auf verschiedene Ebenen darzustellen. Diese Zeichnungen können im Visualizerfenster über einen Button ein- und ausgeblendet werden.  
  
Für die Anwendung der Zeichenfunktionen müssen Strings in den Ausgabekanal geschrieben werden. Die Strings werden gleich behandelt wie Befehle vom Bot an die Simulation. Ein Beispiel String der einen Pfeil zeichnet lautet:  
  
**v arrow row1 col1 row2 col2**  
  
Die Strings werden von einer von uns erstellten Klasse generiert. So sind die Eigenschaften der Zeichenfunktionen besser konfigurierbar.  
  
Der Visualizer ist nützlich um die Algorithmen graphisch darzustellen und hilft dabei auch beim Debuggen.  
  
![Visualizer](https://github.com/antbots/AntBot/blob/master/pics/visualizer.jpg)  
  
Grün: Weg zum Futter, Weiß: Erkundungsweg, Cyan: Angriffslinie  
  
[[AI challenge Github Link](https://github.com/j-h-a/aichallenge)  
  
### 5.2 Eigener Karteneditor  
  
Der Karteneditor ist ein selbst in C# geschriebenes Programm. Mit ihm können Karten in jeder Größe für die Ant-Simulation erstellt werden. Ausführbar ist er über eine .exe und bietet alle in der Ant-Simulation möglichen Spielobjekte zum platzieren an. Außerdem können Karten geladen und gespeichert werden.  
  
![AMG](https://github.com/antbots/AntBot/blob/master/pics/amg.png)  
  
Karteneditor  
  
Die Funktionsweise ist simpel. Die Karte wird in einem 2D-Gitter erstellt, mit x Reihen und y Spalten. Jedes Element (x,y) hat eine Eigenschaft (Wasser, Ameise, Hügel etc.). Diese Eigenschaft wird grafisch dargestellt und beim abspeichern in das Simulationsformat (.map) konvertiert.  
 
Der Karteneditor ist besonders praktisch um Testkarten für den Erkundungsalgorithmus und den Angriffsalgorithmus zu erstellen. Er bietet sich auch als eine Hilfe für das Debuggen, indem Szenarien in denen es zu Fehlern kommt nachgestellt werden können. Im folgenden eine Beispieltestkarte für das Erkunden:  
  
![Exploration](https://github.com/antbots/AntBot/blob/master/pics/exploration_2.png) 
  
Testkarte für die Erkundung  
  
### 5.3 Projekt einrichten  
  
[[ProjektEinrichtung|So wird das Projekt eingerichtet]]  
  
----
  
## 6. Ergebnisse  
  
Bei dem Testen unseres Bots gegen andere Spieler hatten wir Schwierigkeiten. Wir wussten das der Contest 2011 statt fand und damit die Möglichkeit gegen andere Bots in der Rangliste zu spielen nicht mehr vorhanden ist. Wir wussten auch das in dem Forum einige Bots hochgeladen wurden. An dem Kontest haben ca. 8000 Bots teilgenommen.  
 
Getestet haben wir unseren Bot auf zwei unterschiedlichen Karten, eine Weitläufige Karte und auf einer kleinen verwinkelten Karte. Es wurden immer 20 Spiele pro Karte simuliert, d.h unser Bot trat je Karte 20 mal gegen die in der Tabelle genannten Bots an.  
  
###  Vor der Änderung   
  
1. Weitläufige Karte:  
  
![Weitläufige Karte](https://github.com/antbots/AntBot/blob/master/pics/WeitlaeufigeKarte.jpg)  
  
**Es wurden folgende Ergebnise erzieht:**  
  
| Platzierung | Gewonnen | Verloren | Spiele gesamt |
|:-----------:|:--------:|:--------:|:-------------:|
| 1           | 0        | 20       | 20            |
| 80          | 0        | 20       | 20            |
| 106         | 2        | 18       | 20            |
| 297         | 13       | 7        | 20            | 
| 567         | 20       | 0        | 20            |
| 600         | 20       | 0        | 20            |
| 750         | 20       | 0        | 20            |
| 850         | 20       | 0        | 20            |
  
  
2. Kleine verwinkelte Karte:  
  
![Kleine Karte](https://github.com/antbots/AntBot/blob/master/pics/KleineKarte.jpg)  
  
**Es wurden folgende Ergebnise erzieht:**  
  
| Platzierung | Gewonnen | Verloren | Spiele gesamt |
|:-----------:|:--------:|:--------:|:-------------:|
| 1           | 0        | 20       | 20            |
| 80          | 0        | 20       | 20            |
| 106         | 1        | 19       | 20            |
| 297         | 8        | 12       | 20            | 
| 567         | 20       | 0        | 20            |
| 600         | 20       | 0        | 20            |
| 750         | 20       | 0        | 20            |
| 850         | 20       | 0        | 20            |
  
  
Somit befindet sich unser Bot zwischen Rang 106 und 297, da sich das Gewinn / Verlust Verhältnis der Kämpfe zwischen diesen Rängen ausgleicht, bzw. sehr ähnlich ist.  
Wie auch zu erkennen ist, ist unser Bot auf der weitläufigen Karte effektiver als auf der kleinen verwinkelten Karte. Dies liegt an der Verteidigungsstrategie, da sich bei der kleinen Karte die Ameisenhügel näher beieinander befinden und somit schon in frühen Runden, in denen wir noch keine Verteidigung abstellen, der eigene Ameisenhügel zerstört wurde. Und in Kampfsituationen der gegnerische Bot öffters besser reagiert, als unser eigener Bot.  
  
### Nach der Änderung  
Nach der Präsentation haben wir gemerkt das ein Parameter unter 4.6 Gruppieren von Ameisen nicht richtig ist. Hier war eingestellt, das bei der Gruppierung von Ameisen, dass wenn eine Ameise von uns als "gefährdet" markiert wird, alle gegnerischen Ameisen im Angriffsradius + 3 beachtet werden. Dies ist schlecht, da wir somit gegnerische Ameisen (die gar nicht für uns relevant sind ) für das ermitteln der nächsten Züge durch den [[AlphaBeta]] beachten, da die Ameisen die sich zwischen Angriffsradius + 1 > und <= Angriffsradius + 3 für eine Kampfsituation nicht relevant sind. Deswegen haben wir den Wert in Angriffsradius + 1 geändert. Durch diese Änderung ist unser Bot schon einiges stärker geworden, was in der folgenden Tabelle zu sehen ist:  
  
1. Weitläufige Karte:  
  
**Es wurden folgende Ergebnise erzieht:**  
  
| Platzierung | Gewonnen | Verloren | Spiele gesamt |
|:-----------:|:--------:|:--------:|:-------------:|
| 1           | 0        | 20       | 20            |
| 80          | 12       | 8        | 20            |
| 106         | 11       | 9        | 20            |
| 297         | 13       | 7        | 20            | 
| 567         | 20       | 0        | 20            |
| 600         | 20       | 0        | 20            |
| 750         | 20       | 0        | 20            |
| 850         | 20       | 0        | 20            |
  
  
2. Kleine verwinkelte Karte:  
  
**Es wurden folgende Ergebnise erzieht:**  
  
| Platzierung | Gewonnen | Verloren | Spiele gesamt |
|-------------|:--------:|---------:|--------------:|
| 1           | 0        | 20       | 20            |
| 80          | 11       | 9        | 20            |
| 106         | 9        | 11       | 20            |
| 297         | 15       | 5        | 20            | 
| 567         | 20       | 0        | 20            |
| 600         | 20       | 0        | 20            |
| 750         | 20       | 0        | 20            |
| 850         | 20       | 0        | 20            |
  
  
Somit sieht man das diese kleine änderung schon eine große Auswirkung hat und sich unser Bot schon auf Rang 80 - 106 verbessert hat.  
  
### 6.1 Strategien und Taktiken  
  
Unsere Strategie war es so schnell wie mögliche viele Ameisen zu produzieren und später mit Masse anzugreifen. Diese Strategie stellt sich als eine der besten Strategien dar, weshalb auch andere Bots nach dieser Strategie ihr Spiel aufbauen. In der Umsetzung klappt dies auch gut.  
  
Die allgemeine Bewegung der Ameisen könnte jedoch noch verbessert werden. Zum Beispiel fliehen unsere Ameisen bei verwinkelten Karten ungeplant in Ecken aus denen sie nicht mehr fliehen können und sterben dabei. Die Bildung der Angriffslinie ist auch nicht perfekt. Denn es kann sein das eine einzelne gegnerische Ameisen inmitten unseres Gebiets hinein schleicht, wird diese Ameise entdeckt ensteht dort eine Angriffslinie, obwohl dort nicht die wichtige Front ist.  
  
### 6.2 Performance  
  
Der Bot ist, anders als der Bot von [Xathis](https://github.com/xathis/AI-Challenge-2011-bot/blob/master/Strategy.java), durch die Verwendung von Zuständen übersichtlich geschrieben und lässt sich dadurch mit weiteren Zuständen leicht erweitern. Mit einer Konfigurationsdatei kann der Bot zudem durch das verändern der Parameter der Algorithmen angepasst werden.  
  
Die Laufzeit ist jedoch durch den [[AlphaBeta]] Algorithmus bei vielen stattfindenden Kämpfen nicht gut. Ohne den [[AlphaBeta]] Algorithmus kann das offizielle Turnlimit von 500 ms eingehalten werden. Das Turnlimit ist für unsere Spiele jedoch nicht wichtig, da wir an dem Contest nicht aktiv teilnehmen. Deshalb haben wir das Turnlimit erhöht, damit wir den [[AlphaBeta]] Algorithmus nicht durch die Anzahl der beteiligten Ameisen pro Team kürzen müssen. Die Gruppen, die dem [[AlphaBeta]] übergeben werden ( eigene Ameisen Gruppe und die dazugehörige gegnerische Ameisengruppe ) werden auf je 3 Ameisen pro Gruppe begrenzt.  
  
### 6.3 Verbesserungen  
  
Zusätzlich zu dem in Punkt 6.2 Performance beschriebenen Problemes können noch folgende Dinge verbessert werden.  Wenn Ameisen durch den [[AlphaBeta]] Algorithmus zurückweichen, kommt es oft vor das die eigenen Ameisen in Eckhen laufen, aus denen sie nicht mehr herraus kommen und so nicht weiter flüchten können und dadurch dann durch geggnerische Ameisen getötet werden. Dies kann damit behoben werden wenn den Kacheln, auf die sich die Ameisen zubewegen eine gewichtung bekommen. Die Gewichtung währe hoch wenn die Kachel zu offenem Land führt oder gering wenn die Kachel in eine Ecke oder Sackgasse führt.  
  
Ein Weiters Problem ist es, wenn sich eine eigene Ameisenmenge mit hoher Dichte in einem Gebiet befindet und diese nicht im Zustand "Angriff" sind, bewegt sich diese Gruppe nicht effektiv auseinader dadurch bleibt die Gruppe bestehen und bewegt sich nur auf einem kleinen Gebiet hin und her. Da wir für das Berechnen des Weges einer Ameise den [[Astern]] verwenden, müsste beim entdecken einer höheren Ameisendichte diese umgangen werden oder die Gruppe bewegt sich gemeinsam fort und löst sich nach und nach auf. Dieses Problem tritt nicht an der Angriffslinie auf, sondern kann bei schon entdecktem Gebiet ohne gegnerische Ameise in der Nähe auftreten. Dies ist ein Grund warum wir gelegentlich verlieren, da uns diese Ameisen bei Kampfsituationen fehlen.  
  
----
  
## 7. Teammitglieder  
* Benjamin Frank befrank@htwg-konstanz.de  
* Dominik Riemelmoser doriemel@htwg-konstanz.de  
* Felix Riehm feriehm@htwg-konstanz.de  
* Christian Lemke chlemke@htwg-konstanz.de  
  
----