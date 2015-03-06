#Breitensuche  

## Inhaltsverzeichnis  

* 1. Arbeitsweise
* 2. Algorithmus (informell)
* 3. Algorithmus (formal/pseudocode)
* 4. Laufzeit
* 5. Speicherverbrauch
* 6. Erweiterte Breitensuche
* 7. Erweiterte Breitensuche (formal/pseudocode)

Die Breitensuche im englischen breath-first-search BSF genannt, ist ein Verfahren zum "Durchsuchen" bzw. "Durchlaufen" der Knoten eines Graphen.  
Dazu werden zuerst alle Knoten besucht, die vom Ausgangsknoten erreichbar sind. Danach werden die Folgeknoten besucht, die in über die vom Ausgangsknoten besuchten Knoten erreicht werden können usw.  

## 1. Arbeitsweise  

Bei der Breitensuche wird ein Startknoten a ausgewählt. Von diesem Knoten wird nun jede Kante betrachtet und geprüft, ob der durch die Kante verbundene Knoten schon besucht bzw. der gesuchte Knoten ist. Ist es noch nicht der gesuchte Knoten, wird der Knoten in einer Schlange abgespeichert und im nächsten Schritt bearbeitet. Bei der Breitensuche werden zuerst alle direkten nachfolgenden Knoten bearbeitet und nicht wie in der Tiefensuche einem kompletten Pfad in die Tiefe des Graphen gefolgt. Mit Pfad ist hier ein zusammenhängender Ast von Knoten, die in die Tiefe des Graphen gehen gemeint. Sind alle Kanten des Ausgangsknoten besucht worden, wird aus der Schlange der erste Knoten entnommen und das Verfahren wird wiederholt.  


![Breitensuche](https://github.com/antbots/AntBot/blob/master/pics/breitensuche.jpg)

Beispiel für eine Breitensuche


Anhand des Schaubildes "Beispiel für eine Breitensuche" wird die Breitensuche visuell dargestellt. Es werden zuerst due Knoten vom Startpunkt aus besucht, die in einem Schritt zu erreiche sind, das wäre Knoten 2,3,4. Danach werden die Knoten besucht, die in 2 Schritten erreichbar sind, das wäre Knoten 5,6,7,8. Zum Schluss werden die Knoten besucht, die in 3 Schritten erreichbar sind, das wäre dann Knoten 9, 10, 11.  


## 2. Algorithmus (informell)  

1. Bestimme Startknoten, an dem die Suche beginnt. Dieser muss nun als besucht markiert und in einer Schlange gespeicher werden.  
2. Entnehme nun den ersten Knoten aus der Schlange.  
   - ist dies der gesuchte Knoten, kann die Suche abgeborochen werden und der gefundene Konoten wird zurück gegeben.  
   - ansonsten füge alle bisher nicht besuchten Nachfolger dieses Knoten an das Ende der Schlange an und markiere diese als besucht.  
3. Ist die Schlange leer, dann wurde jeder Knoten bereits besucht und der gesuchte Knoten wurde nicht gefunden. Die suche terminiert mit "nicht gefunden".  
4. Beginne wieder mit dem 2. Schritt.  


## 3. Algorithmus (formal/pseudocode)  


    void visit(Vertex v, Graph g) {
        Set<Vertex> besucht = leereMenge ;
        visit(v, g, besucht);
    }

    void visit(Vertex v, Graph g, Set<Vertex> besucht) {
        Queue<Vertex> q;
        q.add(v);
        while( ! q.empty() ) {
            v = q.remove();
            if ( besucht.contains(v) )
                continue;
            besucht.add(v);

        // Bearbeite v:
        println(v);
        for ( jeden adjazenten Knoten w von v )
            if ( ! besucht.contains(w) )
                q.add(w);
    }


## 4. Laufzeit  

Im Worst-Case beträgt die Laufzeit der Breitensuche O(|V| + |E|), da im Worst-Case alle Knoten betrachtet werden müssen, bevor der gesuchte Knoten gefunden wird.  

V(Vertex, Anzahl der Knoten)  

E(Edge, Anzahl der Kanten)  


## 5. Speicherplatzverbrauch  

Der Speicherverbrauch der Breitensuche beträgt O(|V| + |E|) da alle bisher entdeckten Knoten gespeichert werden. Wegen des hohen Speicherverbrauches ist die Breitensuche für große Probleme ungeeignet. Ein ähnliches Verfahren, das aber deutlich weniger Speicherplatz verbraucht ist die iterative Tiefensuche.  


## 6. Erweiterte Breitensuche  
Wir haben die Breitensuche um zwei Zusatzfunktionen erweitert. Erstens, die Breitensuche wurde um ein Flag erweitert, das die Breitensuche abbricht sobald ein Ziel gefunden wurde das in der Liste targets übergeben wurde. Und um ein Flag mit dem die Breitensuche beschränkt werden kann, d.H. die Breitensuche besucht nur die Knoten deren Pfadkosten kleiner gleich der übergebenen Pfadkosten sind.  

## 7. Erweiterte Breitensuche (formal/pseudocode)  


    void extendedBSF(Tile source, List targets, boolean onlyOneTarget, boolean pathCostUsed, int pathCost, Set<Tile> besucht) {
        List result;
        Queue<Tile> q;
        q.add(source);
        while( ! q.empty() ) {
            next = q.remove();
            foreach(neighbour of getNeighboursOf(next)) {
                if(pathCostUsed && pathCostsFor(neighbour) <= pathCost && !besucht.contains(neighbour)){
                    q.add(neighbour);
                } else if ( !pathCostUsed && !besucht.contains(neighbour) ) {
                    q.add(neighbour);
                }

            if(targets.contains(neighbour)) {
            
                if(onlyOneTarget) {
                    return neighbour;
                } else {
                    result.add(neighbour);
                }
            }
        }
    }