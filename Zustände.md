#Zustände  

Auf dieser Wikiseite werden die Verarbeitungsabläufe und die Übergänge der Zustände der Ameisen beschrieben. Das Zustandsdiagramm stellt die Übergänge graphisch dar:

![Zustandsdiagramm](https://github.com/antbots/AntBot/blob/master/pics/zustandsdiagramm.png)

Die möglichen Zustandsübergänge stehen jeweils unter "Zustandwechsel" des jeweiligen Zustands. Die Bedienungen zu den jeweiligen Zuständen sind immer gleich. Außerdem haben die Zustände Prioritäten. Daher sind die Zustandsübergänge der Reihenfolge geordnet, mit der höchsten Priorität am Anfang. Aus den Prioritäten ergibt sich, das die niedrigeren aufgelisteten Bedingungen die höheren Bedingungen nicht erfüllen dürfen. Bei dem initialen Zustand ist dazu ein Beispiel. Alle anderen ergeben sich aus den Bedingungen und der aufgelisteten Reihenfolge.

**Bedingung zu Zustand**,  

*Angreifen: Ameise wird [bedroht ODER wird zu Hilfe gerufen]*  

*Verteidigen: Ameise [beim Hügel UND Bot besitzt mehr als 10 Ameisen]*  

*Futter sammeln: [Futter in der Nähe]*  

*Zu Angriffslinie laufen: [Ameisen im Erkundenzustand >= (Anzahl der eigenen Ameisen * 0.25) + 10]*  

*Erkunden: [Ameisen im Erkundenzustand < (Anzahl der eigenen Ameisen * 0.25) + 10]*  

*Gegnerischer Hügel angreifen: Ameise [befindet sich näher am gegnerischen Hügel als die nähste gegnerische Ameise beim Hügel]*  


##Inhaltsverzeichnis  

* 1. Initial Zustand
* 2. Futter sammmeln
* 3. Erkunden
* 4. Angreifen
* 5. Zu Angriffslinie laufen
* 6. Verteidigen
* 7. Gegnerischer Hügel angreifen


## 1. Initial Zustand  
### 1.1 Beschreibung  

Jede neue erschienene Ameise befindet sich in diesem Zustand. In diesem Zustand wird nur der nächste Zustand entschieden.  

### 1.2 Zustandwechsel   
 * -> Angreifen	....................... [bedroht ODER wird zu Hilfe gerufen]............................................a)  
 * -> Verteidigen ..................... [beim Hügel UND Bot besitzt mehr als 10 Ameisen UND !a]..............b)  
 * -> Futter sammeln ............... [Futter in der Nähe UND !a UND !b]...............................................c)  
 * -> Zu Angriffslinie laufen ....... [Ameisen im Erkundenzustand >= (Anzahl der eigenen Ameisen * 0.25) + 10 UND !a UND !b UND !c]............d)  
 * -> Erkunden ........................ [Ameisen im Erkundenzustand < (Anzahl der eigenen Ameisen * 0.25) + 10 UND !a UND !b UND !c UND !d].....e)  

## 2. Futter sammmeln  
### 1.1 Beschreibung  

Sammelt das nähste Futter das sich im Sichtradius befindet ein.  

### 1.2 Zustandwechsel
 * -> Angreifen
 * -> Gegnerischen Hügel angreifen
 * -> Futter sammeln
 * -> Zu Angriffslinie laufen
 * -> Erkunden

## 3. Erkunden  
### 1.1 Beschreibung  

Es wird ein Spielfeldkachel gesucht das schon lange nicht mehr erkundet worden ist. Auf diese Kachel läuft die Ameise zu bis sie ankommt. Bricht ab wenn ein Zustandswechsel statt findet. Ist sie angekommen und befindet sie sich immer noch im selben Zustand beginnt die Suche von vorne.
### 1.2 Zustandwechsel
 * -> Angreifen
 * -> Gegnerischen Hügel angreifen
 * -> Futter sammeln
 * -> Erkunden

## 4. Angreifen  
### 1.1 Beschreibung  

Eine Ameise greift mit ihrer Gruppe die gegnerische Gruppe an. Der Angriff wird durch den AlphaBeta Algorithmus berechent.  

### 1.2 Zustandwechsel
 * -> Angreifen
 * -> Gegnerischen Hügel angreifen
 * -> Futter sammeln
 * -> Zu Angriffslinie laufen
 * -> Erkunden

## 5. Angriffslinie laufen  
### 1.1 Beschreibung  

Die Ameise sucht den kürzesten Weg zur Angriffslinie und läuft darauf zu bis sie ankommt. Ist sie angekommen beginnt die Suche von vorne. Die Kachel auf der Angriffslinie wird aus der Menge an Kacheln der Angriffslinie zufällig gewählt.  

### 1.2 Zustandwechsel
 * -> Angreifen
 * -> Gegnerischen Hügel angreifen
 * -> Futter sammeln
 * -> Zu Angriffslinie laufen

## 6. Verteidigen  
### 1.1 Beschreibung  

Ameise a, die sich beim Hügel b befindet, sucht den nächsten freien Verteidigungsplatz die sich um den Hügel b befinden (maximal 4). Läuft darauf zu und bleibt dort stehen.  

### 1.2 Zustandwechsel
 * -> Verteidigen

## 7. Gegnerischer Hügel angreifen  
### 1.1 Beschreibung  

In diesem Zustand greifen Ameisen, die sich näher beim gegnerischen Hügel befindet als die nähste gegnerischen Ameise, den Hügel an.  

### 1.2 Zustandwechsel
 * -> Angreifen
 * -> Gegnerischen Hügel angreifen
 * -> Futter sammeln
 * -> Zu Angriffslinie laufen
 * -> Erkunden