#State Pattern  

##Inhaltsverzeichnis  

* 1. Arbeitsweise
* 2. Vor- und Nachteile
* 3. Anwendung


Das State Pattern kommt aus der Softwareentwicklung, ist ein Entwurfsmuster und dient zur Kapsleung unterschiedlicher, zustandsabhängiger Verhaltensweisen einer Objektes.


##1. Arbeitsweise  

Da der Zustand eines Objektes ausschlaggebend ist, wie sich das Objekt verhält, soll durch die übliche Implementierung verhindert werden, dass eine große Swicht-Anweisung verwendet wird. Hierbei soll jede der einzelnen Anweisungen in einer eigenen Klasse ( ConcreteStateX ) implementiert werden. Dadurch wird erreicht, dass der Zustand des Objektes selbst ein Objekt ist. Für die möglichen Zustände wird eine einheitliche Schnittstelle ( State ) definiert. Das Objekt ( Context ), dessen Zustand geändert werden soll, aggregiert eines der Zustandsobjekte ( ConcreteStateX ).

![State Pattern](https://github.com/antbots/AntBot/blob/master/pics/statePattern.jpg)

Beispiel für State Pattern


##2. Vor- und Nachteile 

Vorteile:
- Neue Zustände einfach hinzuzufügen.
- Komplexe Bedingungsanweisungen können umgangen werden.
- Wiederverwendbarkeit von Zustandsobjekten.
- Code wird leserlicher und übersichtlicher.

Nachteile:
- Hoher Implementierungsaufwand bei einfachem Verhalten oder vielen Zuständen, wenn diese Zustände auch nur wenig Aktionen beinhalten.


##3. Anwendung  

Das äußere Verhalten eines Objektes, soll zur Laufzeit verändert werden, in Abhängigkeit von seinem Zustand.