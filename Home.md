Willkommen in der Wiki vom FudgeTutorial. Hier kannst du lernen, wie FUDGE aufgebaut ist und wie du mit seinen Funktionalitäten arbeiten kannst.
(Welcome to the FudgeTutorial wiki!)

# Getting started

Zu aller erst muss das Arbeitsumfeld aufgebaut werden. Hier wird gezeigt, wie du das FUDGE-Repository auf deinem Umfeld installierst und die ersten Blicke auf den FUDGE-Editor

## Erstellen eines GitHub Accounts

dies ist optional, da du auch ohne Konto in der Lage bist, das Repository lokal herunterzuladen. Beachte jedoch, dass kommende Änderung an der Engine nicht übernommen werden und du somit neue Versionen manuell neu runterladen musst.

## FUDGE-Repository herunterladen/clonen
Das FUDGE-Repository über Code -> Clone oder via GitHub Desktop öffnen und das Repository darüber clonen. Wie vorhin schon erwähnt, kann man das Repository einfach als ZIP lokal auf die Arbeitsumgebung herunterladen.

## FUDGE installieren
Um FUDGE installieren zu können, muss man sicherstellen, dass man neben den lokalen Dateien, noch folgendes installiert hat:
* Nodejs - wird benötigt um FUDGE zu installieren und zum Laufen zu bringen. Befolge die Installation auf https://nodejs.org/en
* TypeScript - Dies ist optional, wird aber empfohlen um CustomScripts in FUDGE zu schreiben. Um global TypeScript zu installieren im Terminal npm install -g typescript eingeben. Alternativ, kann man auch JavaScript verwenden, um die Scripts zu schreiben.

Ist dies erledigt, befolge nun folgende Schritte:
* Die ZIP-Datei in den gewünschten Ordner entpacken
* Installiere die benötigten Module via npm install --omit=dev im Terminal in dem Ordner, wo FUDGE enthalten ist oder einfacher die install.bat(nur Windows) laufen lassen.
Wenn das Repository geklont wurde, kann man den ersten Schritt überspringen.
## Editor starten
um den FUDGE-Editor jetzt zu öffnen, hat man folgende Möglichkeiten:
* gebe electron Editor/Electron im Terminal ein
* alternativ kann man auch npm run-script run verwenden
* verwendet die FUDGE.bat datei im Ordner (nur Windows)
## User Interface
Falls die Installation erfolgreich abgeschlossen wurde, sieht man jetzt ein leeres Fenster mit einer Browserkonsole.
[Bild Editor empty]



# Fundamentals
Hier erklären wir die ersten Schritte in FUDGE und wie alles aufgebaut ist, um dir deinen Einstieg in die Engine zu vereinfachen, falls es noch Fragen nach dem Tutorial geben sollte, zögere nicht ein Issue zu schreiben, oder im Discord im Spiellabor nach Hilfe zu rufen.

## Erstellen eines neuen Projektes
Um ein neues Projekt in FUDGE zu starten, geht man unter Project - New , und wählt den Ordner eurer Wahl aus. Der Editor wird dort alle Daten erstellen, du für dein Projekt benötigst, sowie alle Veränderungen vornehmen, die du im Projekt unternommen hast.
## Überblick Editor
## Überblick Ordnerstruktur
Dein Projekt ist nun erstellt. Im Explorer kannst du nun alle Daten anschauen, die FUDGE erstellt hat.
[Bild OrdnerStruktur]
Hier kannst du auch, nach Bedarf, eigene Dateien einfügen, die du für dein Projekt benötigen magst.
## Graph erstellen
Das Projekt wurde erstellt, jedoch ist noch kein Inhalt vorhanden, um das Projekt anzuschauen. Falls du dein Projekt jetzt schon sehen möchtest, wird dir der Internetbrowser folgendes mitteilen:
[Bild ErrorNothingHere]
Um etwas auf dem Browser zu sehen, müssen wir nun einen Graph, ein Mesh und Material in das Projekt hinzufügen.
[BildAblauf addGraph,addMesh,addMaterial]
## (Mesh und Materials erstellen)
## Projekt im Browser testen
Wenn du das Projekt live im Browser testen oder auf anderen Geräten testen möchtest, kannst du dies über
* LiveServer Plugin, welches VSC zur Verfügung stellt
* localhost
* GitHub Pages, wo du dein Projekt auf GitHub hochlädst
## JSON Überblick
[BildInternalJSON]
Im internal.json siehst du alle Ressourcen, die man im Laufe des Projektes erstellt hat, welche Attribute sie verfügen und wie sich zueinander verhalten. Fürs erste, sind die Ressourcen nur da, Zeit diese miteinander zu verknüpfen.
## Graph aufbauen
## Pivot
## Meshes und ihre Parameter
## Materials
## Lights
## HTML-Datei durchgehen
## Autoview-Script
## Coding
## Manipulation
## Loop
## Events
## Arten von Manipulation
## Component-Script
## Interaction