# A*-Algorithmus  

## Inhaltsverzeichnis  

* Arbeitsweise
* Algorithmus (formal/pseudocode)
* Vergleich
* Laufzeit
* Speicherverbrauch

Der A*-Algoritmus dient der Berechnung eines kürzesten Pfades zwischen zwei Knoten mit positiver Kantengewichtung in einem Graph und gehört somit zu den informierten Suchalgorithmen. Der A*-Algorithmus gilt im Allgemeinen als Verbesserung der Dijkstra Algorithmus und gibt immer einen kürzesten Weg zurück, sofern der Zielknoten erreichbar ist.  

Der A* Algorithmus ist wird in zur Wegfindung der Ameisen verwendet. Die Laufzeit ist von großer Bedeutung da er für jede Ameise pro Turn eventuell mehrmals aufgerufen werden kann. Fälle wären zum Beispiel:  
* Finde schnellsten weg zum Gegner oder zum Futter
* Wie weit ist ein Gegner oder ein Futter entfernt
* Finde den schnellsten Weg von A nach B.

In dem Graphen bietet sich die Heuristik mit dem Manhattan-Abstands an.  


## Arbeitsweise  

Bei dem A*-Algorithmus werden immer zuerst die Knoten untersucht, die wahrscheinlich am schnellsten vom Start s zum Ziel z führen, sprich die Knoten die den geringsten Distanzwert haben. Jedem ermittelten Knoten wird der Distanzwert d(s) zugeordnet und gegebenenfalls im Laufe der Suche geupdated, falls ein kürzerer Weg zu diesem Knoten gefunden wurde. Auf diesen Distanzwert wird die Schätzfunktion h(s) darauf addiert. Die Schätzfunktion beinhaltet die geschätzten Kosten vom Startknoten s bis zu dem Zielknoten z. Geht es wie in diesem Beispiel um eine Wegsuche, so ist die Luftlinie eine gute Schätzung.  

Folgende Funktion für die Kosten wird somit verwendet: f(s) = d(s) + h(s)
Damit werden Knoten bevorzugt, die näher dem Zielknoten liegen.  

Die Knoten werden in drei verschieden Klassen eingeteilt.  
 - unbekannte Knoten: sind die Knoten, zu denen kein Weg bekannt ist oder während der Suche die Knoten noch nicht gefunden wurden, somit ist zu Beginn jeder Knoten unbekannt.  
 - bekannte Knoten: sind die Knoten, zu denen ein Weg bekannt ist. Diese Knoten werden in einer Kandidatenliste mit ihren Distanzwerten gespeichert. Aus dieser Liste wird immer der Knoten als nächstes gewählt, der die kleinste Distanz besitzt.  
 - abschließend untersuchte Knoten: sind die Knoten, zu denen ein kürzester Weg bekannt ist.  


## Algorithmus (formal/pseudocode)  

A*-Algorithmus  
Hierbei handelt es sich um ein Beispiel. Der von uns verwendete Algorithmus ist durch verschiedene Funktions-Parameteroptionen hierfür nicht anschaulich.  


    boolean shortestPath (Vertex s, Vertex z, DistanzGraph G, int d[ ], Vertex p[ ]) {

        Set<Vertex> kl = leereMenge // Kandidatenliste
        for (jeden Knoten v) {
            d[v] = unendlich;
            p[v] = undef;
        }
        d[s] = 0; // Startknoten
        kl.insert(s);
        while(! kl.empty() ) {
            lösche Knoten v aus kl mit d[v] + h(v,z) minimal;
            if (v == z) // Zielknoten z erreicht
            return true; // Pfad gefunden
            for( jeden adjazenten Knoten w von v ) {
                if(d[w] == unendlich) // w noch nicht besucht und nicht in Kandidatenliste
                    kl.insert(w);
                if(d[v] + c(v,w) < d[w]) {
                    p[w] = v;
                    d[w] = d[v] + c(v,w);
                }
            }
        }
        return false; // kein Pfad gefunden
    }
  
  
Dijkstra  
  
  
    List<Tile> shortestPath (Tile s, Tile e, DistanzGraph G) {
        Set<Tile> kl = null    ;// Kandidatenliste
        Tile [] p;
        int [] d;
    

        for(jedes Tile v) {
            d[v] = unednlich;
            p[v] = undef;
        }
    
        d[s] = 0;   // Start Tile
        kl.insert(s);

        while(!kl.empty()) {

            loesche Tile v aus kl mit d[v] minimal;
            if ( v == z ) {
                durchlaufe p und baue kuerzsesten weg zusammen
                return kuerzester weg
            }

            for( jedes adjazentes Tile w von v ) {

                if(d[w] == unendlich) // w noch nicht besucht und nicht in Kandidatenliste
                    kl.insert(w);
            
                if (d[v] + c(v,w) < d[w]) {
                    p[w] = v;
                    d[w] = d[v] + c(v,w);
                }
            }
        }
    }
  
  
## Vergleich  
Zur Veranschaulichung wird hier die opensorce Javascript libary [[PathFinding](http://qiao.github.io/PathFinding.js/visual/) verwendet. Die Simulation bietet auch eine gleich positive Kantengewichtung auf einem Manhattan Graph. Es ist möglich Startposition, Ziel und Hindernisse zu platzieren. Die blauen Felder wurden besucht und die grünen Felder die Kandidaten.   

Es wird zum Vergleicht ein einfacher Versuchsaufbau verwendet. Die Zeitangabe ist nur als grobe Schätzung zu Werten. Sie änderte sich bei jedem Versuchsablauf und ist zudem sehr ungenau.  

### Dijkstra  
Dijkstra ist mit den 599 Operationen sehr langsam. Es wird wie in einer Breitensuche in alle Richtungen gleichmäßig gesucht.  

![Dijkstra](https://github.com/antbots/AntBot/blob/master/pics/djkstra.png)

### A* Heuristik Gewicht 0  
Die Einberechnung des Manhattan-Abstandes führt zu einem vielfach besseren Ergebnis. Es werden nur 108 Operationen benötigt.  

![Astar](https://github.com/antbots/AntBot/blob/master/pics/astarw0.jpg)

### A* Heuristik Gewicht 2  
Die Gewichtung der Heuristik führt in den Meisten fällen zu einem noch besseren Ergebnis. Hier waren nur noch 75 Operationen notwendig. Die Heuristik-Gewichtung von 2 oder 3 brachte bei verschiedenen Versuchen im schnitt die besten Ergebnisse.  

![Astar](https://github.com/antbots/AntBot/blob/master/pics/astarw2.jpg)

## Laufzeit  

Der A*-Algorithmus hat hier seine stärke, die zielgerichtete Suche. Somit hat der Algorithmus eine quadratische worst-case Laufzeit, da alle Knoten und Kanten im voraus bekannt sind.  
O(|V|²)  