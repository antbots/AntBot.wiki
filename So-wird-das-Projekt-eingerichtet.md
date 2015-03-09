# Antbots Projekt=
  
  
## Inhalte
Das Eclipseprojekt arbeitet mit einer anderen Laufumgebung("Tools") die nicht auf der Aichallenge Seite zu finden ist. Das Tool-Package der Aichallengeseite enthält keinen Quellcode für den Visualizer. Unter https://github.com/aichallenge/aichallenge ist ein besseres Paket zu finden. Mit dem Paket ist es möglich sich den Visualizer nach eigenen Bedürfnissen anzupassen. Eine solche Anpassung ist bereits auch schon unter https://github.com/j-h-a/aichallenge vorhanden. Mit dieser Erweiterung können auf dem Overlay-Visualizer Objekte gezeichnet und Server mit Workern gestartet werden.  
  
## Installation
Das AntBotsProject in Eclipse einbinden.  
  
### Den Visualizer bauen
Folgen Sie der  Anleitung unter https://github.com/j-h-a/aichallenge/blob/vis_overlay/VIS_OVERLAY.md#stand-alone-real-time-streaming-visualizer.  
Kurz: Sie müssen in der Ordnerstruktur (aichallenge_tools/ants/visualizer/build.xml) bis zu build.xml navigieren und diese ausführen.  
  
### Bauen des Bots
Java Bots müssen in runnable Jars verpackt werden. Dafür gibt es die build.xml im home-Verzeichnis.  
Für jeden Bot unter de/htwg_konstanz/antbots/bots wird eine jar Datei im bots Ordner erstellt.  

### Starten des Spieles
Überprüfen der Startparameter in bot1_live.cmd  
  
## SVN
Das Projekt ist unter http://robosrv.in.htwg-konstanz.de/svn/mobrob/projects/antbots/trunk/AntBotsProject/ zu finden.  
  
## Verzeichnis-aufbau
Wichtige Daten und Verzeichnisse:  
  
* AntBotsProject  
  ** src  
    *** com/aicontest/java_package (Die Java Dateien der Spielschnittstelle)  
    *** de/htwg_konstanz/antbots (Ordner für unseren Code)  
    *** de/htwg_konstanz/antbots/bots (Unsre entwickelten Bots)  
    *** de/htwg_konstanz/antbots/visualizer (Unser eigener Visualizer)  
  ** bots  
  ** aichallenge_tools  
    *** ants (Enthält etwa das gleiche wie das Tools Paket von der Aichallenge Seite)  
      **** maps  
      **** visualizer  
        ***** build.xml (Zum bauen des Visualizers)  
        ***** build/deploy/visualizer.jar (Gebauter Visualizer)  
      **** game.py (Zum starten eines Spieles)  
  * build.xml (Hiermit werden die Bots in jar Dateien gepackt und in den bots Ordner gespeichert)  
  * bot1_live.cmd (Hiermit kann ein Spiel gestartet werden)  
  
## build.xml
Die build.xml erstellt alle selbst programmierten Bots. Soll ein neuer Bot kompiliert werden passen Sie das folgende Codstück an und fügen es in die build.xml ein.  
  
  
    <jar jarfile="${botsJarDir}/NameIhresBots.jar" basedir="${buildDir}">
        <manifest>
            <attribute name="Created-By" value="HTWG_Konstanz AntBots Team" />
            <attribute name="Main-Class" value="${botsBuildPackage}/PackageOfTheBot/NameOfMainClass" />
        </manifest>
    </jar>
  
  
## Spielstarter .cmd/.bat
Hier werden alle Spieleinstellungen gesetzt und das Spiel gestartet.  
Eine kleine Einführung wird hier http://ants.aichallenge.org/using_the_tools.php gegeben.  
  