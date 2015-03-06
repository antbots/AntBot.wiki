# AlphaBeta  

Der [[AlphaBeta]] Algorithmus ist eine Variante des Min-Max Algorithmus. Er wird dazu verwenden den besten Spielzug zu finden und besitzt gegenüber dem Min-Max Algorithmus eine Mechanik, um den Suchbaum zu kürzen.


## Inhaltsverzeichnis  

* 1. Eigenschaften
* 2. Der Algorithmus
** 2.1 Generierung möglicher Züge
** 2.2 Simulation der Züge
** 2.3 Evaluationnsfunktion
** 2.4 AlphaBeta Prunning
** 2.5 Vergleich von Min-Max und AlphaBeta
** 2.6 Laufzeit
* 3. Pseudo-Code



## 1. Eigenschaften  


![Suchbaum](https://github.com/antbots/AntBot/blob/master/pics/suchbaum_alphabeta.png)  

Suchbaum, in dem das beste Ergebniss gefunden werden muss

* **Gewinn**: Ist der Gewinn aus Sicht des eigenen Spielers (MAX).  
* **MAX**: Ist der eigene Spieler. Die Wurzel des Baums ist immer ein MAX-Knoten.  
* **MIN**: Ist der gegnerische Spieler.  
* **Terminalzustand**: Ist der Zustand nachdem der letzte Zug bei einem Baumzweig ausgeführt wurde. Bei diesem Zustand wird das Spielfeld bewertet.  
* **Knoten**: Ein Knoten des Suchbaums entspricht einem Zustand des Spielfelds.  
* **Bewegungsrichtung**: In dem normalen Spiel gibt es 5 Bewegungsrichtungen N: Norden, S: Süden, W: Westen, O: Osten, -: Stehen bleiben. Bei mehreren Ameisen sind die Bewegungsrichtungen in einem Tupel zusammengefasst.  

## 2. Der Algorithmus  
Der AlphaBeta Algorithmus funktioniert im Grunde genau gleich wie der Min-Max Algorithmus. Der einzige Unterschied ist das Hinzukommen einer Kürzungstechnik, womit der Suchbaum gekürzt wird.  

Der Min-Max Algorithmus erstellt einen Suchbaum in dem der bestmögliche Zug für einen Spieler gefunden werden kann. Dabei stellen die Knoten in einer Ebene die Spielfeldzustände der möglichen Züge für einen Spieler dar. Ein Zweig eines Baums ist damit eine Zugreihenfolge von allen Spieler in einer Reihenfolge. Ist die Suchtiefe grösser als die Anzahl der Spieler wird die gleiche Spielerreihenfolge fortgesetzt.  

Bei den Blättern des Baums werden die Evaluationswerte ausgerechnet. Diese werden den Elternknoten übergeben. In dem Elternknoten wird dann entschieden welcher Evaluationswert der Kinderknoten der bessere ist:  

 * MAX-Knoten: Der höchste Wert wird genommen.  
 * MIN-Knoten: Der niedrigste Wert wird genommen. (Da dieser Wert der schlechteste Zug aus der Sicht von MAX ist)  

Das Ergebnis wird wieder weiter nach oben gereicht usw. Die Durchlaufreihenfolge geht nach dem PostOrder-Prenzip (besuche linken Teilbaum; besuche rechten Teilbaum; besuche Wurzel;). Schlussendlich hat also die Wurzel den Evaluationswert der besten Zugreihenfolge. Der Algorithmus wird jede Runde erneut ausgeführt, weswegen nur der erste Zug der Zugreihenfolge relevant ist.  

![Minmax](https://github.com/antbots/AntBot/blob/master/pics/minmax.png)  

Auswertung des Min-Max Algorithmus

Je tiefer der Suchbaum erstellt wird, umso besser ist die Zukunftvorhersage für den berechneten Zug. Jedoch steigt dabei auch die benötigte Rechenzeit. Damit die Rechenzeit verkürzt wird, kann mit einer von vielen Techniken die Zweige des Baumes abgeschnitten werden. Dadurch müssen bei den betroffenen Blättern des Baums der Evaluationsvektor nicht berechnet werden und manche längeren Verzweigungen die in die Tiefe gehen bleiben erspart.  

Solch eine Kürzungstechnik ist zum Beispiel das Shallow Prunning bei dem Max^n^ Algorithmus oder das AlphaBeta Prunning.  

### 2.1 Generierung möglicher Züge  
Für die Erstellung des Suchbaums muss bei jedem Knoten, für den Spieler der am Zug ist, alle möglichen Züge berechnet werden. Ein Zug eines Spielers besteht aus der Bewegung aller seiner Ameisen gleichzeitig. Daraus ergibt sich das ein Zug und somit ein Knoten des Baums, ein n-Tupel mit Bewegungsrichtungen für n Ameisen repräsentiert. Für einen Spielerzug ergibt sich also ein Tupel.  

![Ntupel](https://github.com/antbots/AntBot/blob/master/pics/ntupel.png)

wobei x ein Befehlsobjekt für die Ameise i ist und n die Anzahl der Ameisen. Ein Befehlsobjekt beinhaltet hauptsächlich den Standort der Ameise und die Bewegungsrichtung.  

Die Generierung der Züge wird rekursiv durchgeführt. Beginnend mit der ersten Ameise und abschließend mit der letzten Ameise als Blatt. Bei n Ameisen (n >= 1) sind das n-1 Ebenen, die jeweils die Bewegungen für die n-te Ameise repräsentiert. Bewegungen die nicht zugelassen sind, wie zum Beispiel die Bewegung in Wasser oder auf ein andere freundliche Ameise, werden nicht berücksichtigt.  

![Generierung Züge](https://github.com/antbots/AntBot/blob/master/pics/generierung_zuege.png)  

Baum zur Generierung möglicher Züge  
  
### 2.2 Simulation der Züge  

Damit das Spielfeld an den Blättern des Suchbaums ausgewertet werden kann, müssen die einzelnen Züge der Knoten simuliert werden. Dadurch das die Züge, bei dem zurückspringen im Baum zur Wurzel hin, rückgängig gemacht werden müssen, ist ein Redo-Undo-Manager erforderlich. Dieser wird mit dem [[CommandPattern]] realisiert. Die Simulation der Ameisen wird durch Kopien von den beteiligten Ameisen durchgeführt. Informationen über Spielobjekte wie Wasser, Futter oder Land werden aus dem Orginalspielfeld genommen, da sich diese durch die Simulation nicht verändern. Es werden also nur die Positionen in den Ameisen-Objekten geändert.  

Die Auswertung erfordert außerdem das Ameisen, die während der Simulation in den vorherigen Zügen gestorben sind, tatsächlich sterben. Daher wird jedesmal wenn der MIN-Spieler sein Zug ausgeführt hat, die toten Ameisen entfernt. Der Grund dafür ist das der [[AlphaBeta]] Algorithmus für rundenbasierte Spiele ausgelegt ist. Die Spieler bewegen in einer Runde jedoch alle gemeinsam ihre Ameisen, und somit ist eine Runde dann vollendet, wenn der [[AlphaBeta]] Algorithmus beide Spieler bewegt hat.  

### 2.3 Evaluationsfunktion  
Die Evaluationsfunktion wird dafür benötigt, um damit den bestmöglichen Zug zu finden. Die Funktion ist eine statische Bewertungsfunktion. Sie analysiert das momentane Spielfeld und liefert den Gewinn des MAX Spielers zurück. Die Kampfauswertung ist ein Nullsummenspiel. Somit ist der Gewinn der Verlust für den MIN Spieler.  

Es gibt drei verschiedene Angriffstrategien bei denen die Evaluationsfunktion jeweils anderst berechent wird. In allen Evaluationsberechnungen werden die „directionPoints“ verwendet. Diese dienen dazu die Ameisen auf die Gegner hinzu zu bewegen, falls die verfeindeten Ameisen weit auseinander liegen.  
directionsPoints ist eine positive Zahl die berechnet wird, indem für jede Ameise eines Spielers pro Spielzug geprüft wird ob diese sich in Richtung des Gegners bewegt hat. Hat sie das getan, erhöht sich die Punktzahl um eins.  

Die drei Angriffsstrategien werden alle gleich berechnet, jedoch anders gewichtet (Parameter w). Der Bewertungswert wird bestimmt, indem die Summe der toten Ameisen des MIN Spielers, die Spieler MAX getötet hat, berechnet wird. Die Summe wird mit den eigenen toten Ameisen subtrahiert und anschließend mit den directionPoints addiert. Desto höher die Zahl der getöteten Ameisen, umso höher ist also der Bewertungswert. Die Bewertungsfunktion lautet:  

w1 * getöteteGegnerischeAmeisen + w2 * eigeneToteAmeisen + directionPoints  


Die Gewichtungen je nach Strategie:  

**Aggressiv**:  

w1 = 100  
w2 = -50  
  
Die Gewichtung mindert die eigenen toten Ameisen  um die Hälfte und steigert dadurch die Bedeutung der getöteten Ameisen.  
  
**Neutral**:  
w1 = 1  
w2 = -1  
  
Mit dieser Variante bleibt die Kampfauswertung unverändert.  
  
**Passiv**:  
w1 = 50  
w2 = -100  
  
Die Gewichtung mindert die getöteten Ameisen um die Hälfte und steigert dadurch die Bedeutung der eigenen toten Ameisen.  
  
### 2.4 AlphaBeta Prunning  
Der Min-Max Algorithmus erstellt den kompletten Suchbaum bis zur gegebenen Tiefe und macht daraufhin seine Weitergaben. Beim AlphaBeta Prunning wird die Erstellung des Baums und die Weitergabe verschachtelt.  
  
**Motivation**:  
  
Einige erlangte Werte aus dem Baum stellen Informationen zur Verfügung, wodurch andere Teile des Baums die noch nicht generiert wurden redundant sind und nicht erzeugt werden müssen.  

**Eigenschaften**:  
 * Die (temporären) Werte bei den MAX-Knoten sind Alpha-Werte.  
 * Die (temporären) Werte bei den MIN-Knoten sind Beta-Werte.  

**Funktionsweise**:  
 * Baum wird nach dem Tiefensucheverfahren von links nach rechts erstellt.  
 * Gebe die Gewinnwerte der Knoten als anfängliche Schätzung zu den Elternknoten.  
 * Wenn ein Alpha-Wert größer oder gleich ist als der Beta-Wert von einem Nachkömmlingsknoten, dann stoppe die Erstellung der Kinder des Nachkömlings.  
 * Wenn ein Beta-Wert kleiner oder gleich ist als der Alpha-Wert von einem Nachkömmlingsknoten, dann stoppe die Erstellung der Kinder des Nachkömlings.  

![AlphaBeta](https://github.com/antbots/AntBot/blob/master/pics/alphaBeta.png)  

AlphaBeta Prunning. Die MIN-Werte können nur kleiner werden. Die MAX-Werte können nur größer werden

### 2.5 Vergleich von Min-Max und AlphaBeta  
In der nachfolgenden Tabelle wird der AlphaBeta Algorithmus mit dem Min-Max vergleichen. Der Vergleich benutzt 4 verschiedene Testkarten, um die Anzahl der Aufrufe der Bewertungsfunktionen aufzuzeigen (also wie oft der Algorithmus in den Terminalzustand gelangt). Die Karten verwenden jeweils 3 gegnerische und 3 eigene Ameisen die sich gegenüber stehen.  

![Vergleich Norden](https://github.com/antbots/AntBot/blob/master/pics/vergleich_norden.png)  

![Vergleich Osten](https://github.com/antbots/AntBot/blob/master/pics/vergleich_osten.png)  

![Vergleich Süden](https://github.com/antbots/AntBot/blob/master/pics/vergleich_sueden.png)  

![Vergleich Westen](https://github.com/antbots/AntBot/blob/master/pics/vergleich_westen.png)  


Für den nächsten Zug wird der AlphaBeta Algorithmus mit zwei Halbzügen (Jeder Spieler zieht einmal) angewandt und die Statistiken erstellt. Der Min-Max Algorithmus würde auf jeder Testkarte 5^3^ * 5^3^ = 15625 Bewertungen ausführen. Der prozentuale Anteil der Bewertungen des AlphaBeta Algorithmus von den benötigten Min-Max Bewertungen sind in der Tabelle in der zweite Zeile aufgelistet.  


|           |**Testkarte1**|**Testkarte2**|**Testkarte3**|**Testkarte4**|
|-----------|:------------:|:------------:|:------------:|:------------:|
|Bewertungen|270           |403           |652           |705           |
|in %       |1,72          |2,57          |4,17          |4,51          |

Es ist zu sehen das der [[AlphaBeta]] Algorithmus deutlich weniger Bewertungen durchführt. Es ist auch zu sehen das die Anzahl der Bewertungen mit den Testkarten zunimmt, obwohl die Situation die gleiche ist. Die Veränderung kommt dadurch zustande, weil bei der Erstellung des Baums die Bewegungen mit der Reihenfolge Norden, Osten, Süden, Westen und stehen bleiben ausgeführt werden. Auf der ersten Testkarte ist der beste Zug nach Norden zu fliehen. Da die Bewegungen nach Norden zuerst ausgeführt werden, wird der optimale Zug schneller gefunden, da der Baum von links nach rechts aufgebaut wird. Die restlichen Teilbäume können darauffolgend gekürzt werden. Aus diesem Grund entsteht die Erhöhung der Bewertungen mit den unterschiedlichen Ausrichtungen der Ameisen bei der gleichen Situation. An diesem Beispiel erkennt man daher auch, das eine Sortierung der Züge einen Laufzeitvorteil mit sich bringen würde.  

### 2.6 Laufzeit  
Die Laufzeiten sind: 
  
**Best Case**:  
O(b^d/2^), man könnte zweimal so tief suchen wie der Min-Max, mit der gleichen Laufzeit.  
  
**Average Case**:  
O((b/log(b))^d^)  
  
**Worst Case**:  
O(b^d^), es findet keine Kürzung statt. Laufzeit wie Min-Max.  
  
b ist der Verzweigugnsfaktor  
d ist die Tiefe des Baums  
  
Mögliche Verbesserungen bringen folgende Möglichkeiten (wurden aber nicht angewendet):  
 * Neuanordnung von Zügen  
 * Symmetrie des Spielfelds ausnutzen  
 * Zeitlich die Suche abbrechen und einen Heuristischen Wert für die Auswertung benutzen  
 * Züge ignorieren die, die gleiche Auswirkung haben  
 * Züge die nicht sinnvoll sind ignorieren  

## 3. Pseudo-Code  
  
Hauptprogramm (Auszug):  
  
    gespeicherterZug = NULL;
    int gewuenschteTiefe = 4;
    int bewertung = max(gewuenschteTiefe, -unendlich, +unendlich);
    if (gespeicherterZug == NULL)
        es gab keine weiteren Zuege mehr;
    else
        gespeicherterZug ausführen;


Der Algorithmus Teil 1:  
  
    int max(int tiefe, int alpha, int beta) {
        if (tiefe == 0 or keineZuegeMehr(spieler_max))
            return bewerten();
        int maxWert = alpha;
        generiereMoeglicheZuege(spieler_max);
        while (noch Zug da) {
            fuehreNaechstenZugAus();
            int wert = min(tiefe-1, maxWert, beta);
            macheZugRueckgaengig();
            if (wert > maxWert) {
                maxWert = wert;
                if (maxWert >= beta)
                    break;
                if (tiefe == anfangstiefe)
                    gespeicherterZug = Zug;
            }
        }
        return maxWert;
    }
  
  
Der Algorithmus Teil 2:  
  
  
    int min(int tiefe, int alpha, int beta) {
        if (tiefe == 0 or keineZuegeMehr(spieler_min))
            return bewerten();
        int minWert = beta;
        generiereMoeglicheZuege(spieler_min);
        while (noch Zug da) {
            fuehreNaechstenZugAus();
            int wert = max(tiefe-1, alpha, minWert);
            macheZugRueckgaengig();
            if (wert < minWert) {
                minWert = wert;
                if (minWert <= alpha)
                    break;
            }
        }
        return minWert;
    }
 

[Quelle](http://de.wikipedia.org/wiki/Alpha-Beta-Suche#Implementierung)