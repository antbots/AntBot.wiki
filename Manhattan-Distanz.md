# Manhatten-Distanz  

Die Manhatten-Distanz (Manhatten-Metrik) ist eine Metrik, die die Distanz zwischen zwei Punkten definiert. Die Definition lautet wie folgt: Distanz zwischen zwei Punkten ist die Summe der absoluten Differenzen ihrer Einzelkoordinaten.  
Ein Punkt besitzt eine X- und eine Y- Koordinate was jeweils als Einzelkoordinate bezeichnet wird. Mit absoluten Differenz ist der Betrag der Differenz gemeint.  

a(x,y) bedeutet Punkt a hat eine X-Kooridnate und eine Y-Koordinate.  

d(a,b) bedeutet Manhatten-Distanz zwischen Punkt a und Punkt b.  

## 1. Mathematische definition  

![Manhatten Distanz](https://github.com/antbots/AntBot/blob/master/pics/ManhattenDistanz.jpg)



![Beispiel Manhatten Distanz](https://github.com/antbots/AntBot/blob/master/pics/BeispielManhattenDistanz1.jpg)

i = Dimesion des Raumes in dem der Punkt liegt, bei uns ist die auf x-Achse und y-Ache begrenzt. Somit ist es ein 2-dimensionaler Raum.  


## 2. Beispiel    

Die Manhatten-Distanz zwischen den Punkten (1,5) und (6,1) in einem zweidimensionalen Raum ist:  
  
![Beispiel Manhatten Distanz](https://github.com/antbots/AntBot/blob/master/pics/BeispielManhattenDistanz.jpg)
  
  
  
d((1,5),(6,1) = | 1 - 6 | + | 5 - 1 | = 9  
  
  
Es giebt viele wege, die die Distanz von 9 besitzen.  

## 3. Erweiterung  

Bei unserer Karte Handelt es um eine Kugel, d.h. wenn man über den Rand läuft kommt man auf der gegenüberliegenden Seite herraus. Dafür muss die Berechnung der Manhatten-Distanz angepasst werden.
  
  

![Manhatten Distanz Erweitert](https://github.com/antbots/AntBot/blob/master/pics/ManhattenDistanz-Erweitert.jpg)
  
Mit col sind die Anzahl der Spalten, row sind die Anzahl der Zeilen gemient, die die Karte hat.