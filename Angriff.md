## Angriff  

Ameisen bekämpfen sich automatisch sobald sich gegnerische Ameisen im Angriffsradius befinden.  

Mit folgendem Pseudocode wird ermittelt ob eine Ameise stirbt:  
  
  
    function COMBATRESOLUTION
        for all Ants do
            for all enemy ants within At tackRadius of Ant do
                if (enemies within At tackRadius of Ant) >= (enemies within At tackRadius of EnemyAnt) then
                    mark Ant as dead
                    break enemies loop
                end if
            end for
        end for

        for all Ants do
            if Ant is marked as dead then
                remove Ant from the game
            end if
        end for
    end function
 
  
enemies(ant) in range of ant gibt die Anzahl der gegnerischen Ameisen zurück, die sich im Angriffsradius von ant befinden.  

Bsp.:
..A.B..  (im Angriffsradius von Ameise A befindet sich Ameise B / im Angriffsradius von Ameise B befindet sich die Ameise A)  
enemies(A) in range of A liefert 1, da sich Ameise B im Angriffsradius von A befindet.  
enemies(B) in range of B liefert 1, da sich Ameise A im Angriffsradius von B befindet.  

Bespiel:  

**Eins gegen Eins**:  
  
Es gibt eine Ameise A und eine Ameise B sie befinden sich im Angriffsradius des jeweils anderen.  

![1vs1](https://github.com/antbots/AntBot/blob/master/pics/1vs1.png)

Mittels "enemies(ant) in range of ant" Pseudocodes wird die Anzahl der "angreifenden" Ameisen für jede Ameise ermittelt.  
D.h.  
  
  
enemies(A) in range of A liefert 1, da sich Ameise B im Angriffsradius von A befindet.  
enemies(B) in range of B liefert 1, da sich Ameise A im Angriffsradius von B befindet.  

![1vs1 1](https://github.com/antbots/AntBot/blob/master/pics/1vs1_1.png)

Da enemies(A) in range of A liefert 1 und enemies(B) in range of B liefert 1 ist die Ungleichung 1 >= 1 erfüllt und beide Ameisen werden als tot markiert.  
Somit sterben Ameise A und Ameise B.  

![1vs1 2](https://github.com/antbots/AntBot/blob/master/pics/1vs1_2.png)
  
  
**Zwei gegen Eins**:  
  
Es gibt eine Ameise A und zwei Ameisen B. Im Angriffsradius von Ameise A befinden sich beide Ameisen B. In beiden Angriffsradius der beiden Ameisen B befindet sich die Ameise A.  

![2vs1](https://github.com/antbots/AntBot/blob/master/pics/2vs1.png)
  
  
enemies(A) in range of A liefert 2, da sich zwei Ameise B im Angriffsradius von A befindet.  
enemies(B) in range of B liefert 1, da sich Ameise A im Angriffsradius von B befindet.  
  
![2vs1 1](https://github.com/antbots/AntBot/blob/master/pics/2vs1_1.png)
  
Nur Ameise A stirbt.  
  
![2vs1 2](https://github.com/antbots/AntBot/blob/master/pics/2vs1_2.png)
  
**Eins gegen Eins gegen Eins**:  
  
Es gibt eine Ameise A, eine Ameise B und eine Ameise C. Die Ameisen befinden sich jeweils im Angriffsradius des anderen.  
  
![1vs1vs1](https://github.com/antbots/AntBot/blob/master/pics/1vs1vs1.png)
  
Ameise A hat zwei Gegner im Angriffsradius , Ameise B und Ameise C, A: 2.  
Ameise B hat zwei Gegner im Angriffsradius , Ameise A und Ameise C, B: 2.  
Ameise c hat zwei Gegner im Angriffsradius , Ameise A und Ameise B, C. 2.  
enemies(A) in range of A liefert 2, da sich Ameise B und Ameise C im Angriffsradius von A befindet.  
enemies(B) in range of B liefert 2, da sich Ameise A und Ameise C im Angriffsradius von B befindet.  
enemies(B) in range of B liefert 2, da sich Ameise A und Ameise C im Angriffsradius von B befindet.  
  
![1vs1vs1 1](https://github.com/antbots/AntBot/blob/master/pics/1vs1vs1_1.png)
  
Alle Ameisen sterben  
  
![1vs1vs1 2](https://github.com/antbots/AntBot/blob/master/pics/1vs1vs1_2.png)  
  
  
**Wall Punch**:  
  
![Wallpunch](https://github.com/antbots/AntBot/blob/master/pics/wallpunch.png)  
  
Die mittlere B Ameise in der untersten Reihe überlebt, da sie sich  "nur" im Angriffsradius von den drei mittleren A Ameisen befindet und dise Ameisen ein höherer Gegnerzähler besitzen.  
  
![Wallpunch 1](https://github.com/antbots/AntBot/blob/master/pics/wallpunch_1.png)  
  
Die A Ameise (Gegnerzähler = 1) stirbt nicht, da sie sich nur im Angriffsradius von einer B Ameise (Gegnerzähler = 5 ) befindet und die B Ameise ein höheren Gegnerzähler besitzt.  

![Wallpunch 2](https://github.com/antbots/AntBot/blob/master/pics/wallpunch_2.png)  
  