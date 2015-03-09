# Max^n^ 
  
Der Max^n^ Algorithmus ist eine Verallgemeinerung des Min-Max Algorithmus auf n-Spieler. Er wird dazu verwenden den besten Spielzug zu finden.  
 
Der max^n^ Algorithmus ist ähnlich wie der AlphaBeta bzw. der Min-Max Algorithmus, weswegen auf dieser Wikisseite an vielen Stellen auf dessen Wiki-Seite verlinkt wird. Das heißt die Beschreibung des max^n^ ist mit dem Gedanken geschrieben worden, das der Leser die Beschreibung zum AlphaBeta Algorithmus schon gelesen hat.  
  
  
## 1. Eigenschaften
Die Eigenschaften bleiben gleich wie beim [[AlphaBeta]] Algorithmus. Der einzige Unterschied ist das der Gewinn an den Blättern des Baums nun ein n-Tupel der Gewinne der jeweiligen Spieler ist und kein MAX bzw. MIN Spieler existiert. Die Nummern der Spieler werden in die Knoten hineingeschrieben.  
  
## 2. Der Algorihmus  
Das Prinzip des Algorithmus ist der gleiche wie beim Min-Max Algorithmus. Der Unterschied ist das anstatt einer einzelnen Zahl, der den Gewinn des Max Spielers darstellt, nun die Gewinne aller Spieler in einem Tupel verwendet wird. Ist also ein Spieler i an der Reihe seinen besten Zug zu wählen, so vergleicht er jeweils die Zahlen an dem Index i in den Tupeln. Anders als beim Mi-nMax Algorithmus wählt jeder Spieler die höchste Zahl. Die Tupel werden daraufhin nach oben weitergereicht. Der Rest bleibt gleich.  

![Maxn](https://github.com/antbots/AntBot/blob/master/pics/maxn.png)  

Ausgewerterter max^n^ Suchbaum ohne Kürzung.  
Der beste Zug für Spieler eins ist der rechte Ast bei der Wurzel. ([[https://www.clear.rice.edu/comp405/s14/lectures/gametheory/Korf_Multi-player-Alpha-beta-Pruning.pdf|Quelle]]: Seite 100)  

### 2.1 Generierung möglicher Züge  
siehe [[AlphaBeta]].
  
### 2.2 Simulation der Züge  
siehe [[AlphaBeta]].
  
### 2.3 Evaluationsfunktion
Die Bewertungsfunktion ist eine andere als beim [[AlphaBeta]] Algorithmus. Der Grund dafür ist das für jeden Spieler eine postive Gewinnzahl errechent werden muss. Es ist in dem Sinne also kein Nullsummenspiel mehr.  
  
Die Bewertungsfunktion liefert bei n Spielern einen Vektor, der Dimension n mit positiven Werten zurück. Ein größerer Wert entspricht eine bessere Situation für den jeweiligen Spieler. Dies ergibt also:  
  
![Nvektor](https://github.com/antbots/AntBot/blob/master/pics/nvektor.png)  
  
wobei ![x größer null](https://github.com/antbots/AntBot/blob/master/pics/xgroessernull.png) ein Bewertungswert für den Spieler i ist und n die Anzahl der Spieler.  
  
Im folgenden die Berechnung von zwei der Strategien (Es werden immer noch die directionPoints aus dem [[AlphaBeta]] Algorithmus verwendet):  
  
'''Aggressiv''':  
  
Für Spieler i wird der Bewertungswert bestimmt, indem die Summe der toten Ameisen der anderen Spieler, die Spieler i getötet hat, berechnet wird. Anschließend wird das Ergebnis mit den directionPoints addiert. Desto höher die Zahl der getöteten Ameisen, umso höher ist also der Bewertungswert.  
Die Berechnung führt dazu das die Ameisen des Spielers i es als gut betrachtet Ameisen zu töten. Ohne Rücksicht auf eigene Verluste.  
  
![st agressiv](https://github.com/antbots/AntBot/blob/master/pics/st_agressiv.png)  

wobei x die Anzahl der getöten Ameisen und z die directionPoints ist.  
  
  
'''Neutral''':  
  
Für Spieler i wird der Bewertungswert bestimmt, indem die Summe der toten Ameisen der anderen Spieler, die Spieler i getötet hat, berechnet wird. Dieser Wert wird mit den eignen toten Ameisen subtrahiert. Anschließend wird das Ergebnis mit den directionPoints addiert. Desto höher die Zahl der eigenen toten Ameisen, umso geringer wird der Bewertungswert. Ist die Zahl kleiner als 0 wird sie auf 0 gesetzt.  
Die Berechnung führt dazu das die Ameisen des Spielers i es als gut betrachtet Ameisen zu töten. Jedoch wird Rücksicht auf eigene Verluste genommen.  
  
![st passiv](https://github.com/antbots/AntBot/blob/master/pics/st_passiv.png)  
wobei x die Anzahl der getöten Ameisen, y die Anzahl der eigenen toten Ameisen und z die directionPoints ist.  
  
### 2.5 Social Oriented Search
SOS ist eine Methode um die Beziehungen zwischen den Spielern zu beschreiben und diese in das Spiel einfließen zu lassen. Es geht darum wie stark sich ein Spieler für einen Gewinn eines anderen Spielers oder sein eigenen Gewinn interessiert. Grafisch lässt sich dies folgend darstellen:  
  
![sos](https://github.com/antbots/AntBot/blob/master/pics/sos.png)  
  
Spektrum der sozialen Orientierung  
  
Soziale Orientierungen werden als eine Matrix repräsentiert. Ein Element (i,j) einer Matrix repräsentiert, wie stark sich Spieler i für den Gewinn von Spieler j interessiert. Beispielsweise bedeutet die Matrix  
  
![sos matrix](https://github.com/antbots/AntBot/blob/master/pics/sos_matrix_bsp.png)  
  
das Spieler 1 individualistisch und Spieler 2 aggressiv gegenüber Spieler 1 ist.  
Damit SOS für jede Spieleranzahl funktioniert, muss die Matrix dynamisch ihre Größe anpassen. Auch wenn zu Beginn bekannt ist das es sich um ein 7 Spieler Spiel handelt, kann es während dem Spiel zu einem Kampf zwischen 3 verschiedene Ameisenteams geben. Eine statische Matrix würde daher nicht funktionieren.  
  
Schlussendlich wird die SOS-Matrix mit den Evaluationsvektoren multipliziert.  
  
Beispiel Matrizen:  
  
**Normal**:  
  
Spieler i interessiert nur sein eigener Gewinn (Inividualismus).  
  
![Matrix neutral](https://github.com/antbots/AntBot/blob/master/pics/matrix_neutral.png)  
  
'''Paranoid''':  
  
Spieler i (i!=1) möchte den Gewinn von Spieler 1 minimieren.  
  
![Matrix paranoid](https://github.com/antbots/AntBot/blob/master/pics/matrix_paranoid.png)  
  
### 2.4 Shallow Prunning 
Für das Shallow Prunning ist das Einführen neuer Begriffe notwendig notwendig:  
  
 * **Globale obere Grenze**: ist eine Zahl die, die Summe der Gewinneinträge eines Vektors nicht überschreiten darf. In unserem Beispiel ist das 9.  
 * **Lokale untere bzw. obere Grenze**: ist eine Zahl beim Index i in einem Bewertungsvektor, die von den Vektoren der Nachkömmlingsknoten beim Index i nicht unterschritten oder überschritten werden darf (z.B.: im Bild, Knoten h).  
  
Die Bewertungsvektoren müssen daher auf auf die obere Grenze normalisiert werden damit die Kürzung funktioniert.  
  
**Funktionsweise**:  
  
Bei den gleichen Situation, bei dem beim AlphaBeta Algorithmus der Beta- bzw. Alpha-Wert gesetzt wird, werden lokale Grenzen für die Einträge des Vektors gesetzt. Die Gründe für die Grenzen sind die gleichen wie beim AlphaBeta Algorithmus. Zum Beispiel ist bei dem Vektor beim Knoten a an der Stelle 0 der Eintrag auf >=3 gesetzt, da Spieler 1 nachdem der Vektor (3,3,3) nach oben gereicht wurde, nur Züge wählt die einen größeren Wert als 3 haben. Die anderen Einträge dieses Vektors können daher auf <= 6 gesetzt werden, weil die globale obere Grenze von 9 nicht überschritten werden darf. Nach dem gleichen Prinzip wie beim AlphaBeta können nun Zweige gekürzt werden. Zum Beispiel können die restlichen Äste bei Knoten f ignoriert werden, da Spieler 2 aufjedenfalls ein Vektor mit einer Zahl größer als 7 wählt. Die restlichen Einträge müssen also <= 2 sein. Spieler eins wählt jedoch einen Zug der ihm einen Gewinn größer als 3 gibt. Daher können die Züge gekürzt werden.  
  
![Maxn cut](https://github.com/antbots/AntBot/blob/master/pics/maxn_cut.png)  

max^n^ Suchbaum mit Kürzung. Der beste Zug für Spieler eins ist der linke Ast bei der Wurzel. ([[https://www.clear.rice.edu/comp405/s14/lectures/gametheory/Korf_Multi-player-Alpha-beta-Pruning.pdf|Quelle]]: Seite 102)  
  
Die Kürzungtechniken des max^n^-Suchbaums, wie zum Beispiel des Shallow Prunning, sind nicht optimal und sind gegenüber der AlphaBeta Kürzung, des zwei-Spieler-Algorithmus Min-Max, schlechter. Daher ist das Finden einer besseren Kürzungstechnik für den Mehrspieler-Algorithmus immer noch Teil der Forschung.  
  
  
### 2.5 Laufzeit
  
Die Laufzeit ist:  
  
**Average**: b^d  
  
b: symptotischer Verzweigungsfaktor  
d: Baumtiefe  
  
Für unser Problem ergibt sich also folgendes:  
  
b = 5^n^ (n = Anzahl der Ameisen; 5 = Anzahl der Bewegungsrichtungen;)  
  
Insg.: (5^n^)^d^  
  
Dieses Laufzeitproblem war der Grund, wieso wir auf den [[AlphaBeta]] Algorithmus umgestiegen sind.  
  
## 3. Pseudo-Code
  
  

    max^n(Node, Player, Bound){

        if( Node is terminal ){
            return evaluation;
        }
   
        Best = Shallow(first Child, next Player, Sum);

        foreach( remaining Child) {
            if( Best[Player] > = Bound){
                return Best;
            }
            Current = Shallow(Child, next Player, Sum - Best[Player]); 
            if( Current[Player] > Best[Player]){
                Best = Current;
            }
        }
        return Best;
    }
  
([[https://www.clear.rice.edu/comp405/s14/lectures/gametheory/Korf_Multi-player-Alpha-beta-Pruning.pdf|Quelle]]: Seite 103)