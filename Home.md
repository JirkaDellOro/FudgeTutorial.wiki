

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

![BildEditorEmptyScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/106c0813-64b7-4913-b643-1c35768cd912)


# Fundamentals
Hier erklären wir die ersten Schritte in FUDGE und wie alles aufgebaut ist, um dir deinen Einstieg in die Engine zu vereinfachen, falls es noch Fragen nach dem Tutorial geben sollte, zögere nicht ein Issue zu schreiben, oder im Discord im Spiellabor nach Hilfe zu rufen.

## Erstellen eines neuen Projektes
Um ein neues Projekt in FUDGE zu starten, geht man unter Project - New , und wählt den Ordner eurer Wahl aus. Der Editor wird dort alle Daten erstellen, du für dein Projekt benötigst, sowie alle Veränderungen vornehmen, die du im Projekt unternommen hast.

## Überblick Editor
Ist das Projekt erstellt, kann man nun die Tabs für das editieren des Projektes öffnen. Im Project-Tab kannst du neue Projekte erstellen, vorhandene laden und dein derzeitiges speichern. Im Edit-Tab kannst du alle Tabs einsehen, die du für deine Arbeit verwenden kannst. diese Tabs lassen sich beliebig schließen und öffnen lassen, als auch beliebig im Fenster verschieben. Dies ermöglicht es deine Arbeitsumgebung nach eigenen Belieben zu gestalten. Im Debug-Tab kannst du die Browserkonsole öffnen, falls du die mal aus versehen geschlossen hast oder das Fenster im Vollbild anzeigen lassen. 

![BildEditorAufbauExampleScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/bb2671fb-e08a-476c-b042-f707c5a9d483)

Gut ist es zu wissen, das Theme vom Editor kannst du nach belieben ändern oder sogar selber eins gestalten. Gehe dabei unter HTML - Fudge.html und kommentiere das gewünschte Theme um oder lege ein neues Stylesheet an und binde es dann dort ein.

![BildLinkTheme](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/b7d5389c-7bd4-4f65-95fd-7f1211c68577)

Wichtig! Um Fehler frühzeitig zu erkennen und zu beobachten ist es ratsam, die Browserkonsole im Editor, als auch im Internetbrowser immer offen zu haben. Man kann auch die Meldungen von Fudge erweitern, indem man in der Browserkonsole die Meldungen erweitert. 

![BildChangeBrowserConsoleSettings](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/1bf8168c-844e-48e5-a252-62faa63ac8ea)

## Überblick Ordnerstruktur
Da das Projekt lokal in deinem Ordner gespeichert ist, kannst du diese auch im Explorer einsehen. Hier werden alle Ressourcen erstellt und gespeichert, die du für dein Projekt benötigst.

![OrdnerStruktur](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/eecdf856-7396-4995-b6d9-15cb96866564)

Hier kannst du auch, nach Bedarf, eigene Bilder, Grafiken, Models einfügen, die du für dein Projekt benötigen magst. Lege am besten für externe Daten einen neuen Ordner an, um die Übersicht zu behalten.

## Graph erstellen
Das Projekt wurde erstellt, jedoch ist noch kein Inhalt vorhanden, um das Projekt anzuschauen. Falls du dein Projekt jetzt schon sehen möchtest, wird dir der Internetbrowser folgende Fehlermeldung mitteilen:

![BildNothingHereScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/4b561b83-d33d-4483-aecb-7df9c31d1865)

Um etwas auf dem Browser zu sehen, müssen wir nun einen Graph, ein Mesh und Material in das Projekt hinzufügen. Um dies zu tun, rechtsklickt man auf Internal im Editor und befolgt die Schritte auf dem folgenden Bild:

![BildAblaufCreateMesh](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/21f603d5-7e23-425a-b4ca-bd2e81428587)

## Projekt im Browser testen
Wenn du das Projekt live im Browser testen oder auf anderen Geräten testen möchtest, kannst du dies über
* LiveServer Plugin, welches VSC zur Verfügung stellt. 
* localhost
* GitHub Pages, wo du dein Projekt auf GitHub hochlädst

## JSON Überblick
Wenn du auf deiner Entwicklungsumgebung die internal.json Datei anschaust, wirst du alle Ressourcen sehen, die FUDGE im Laufe des Projektes erstellt hat, welche Attribute sie verfügen und wie sich zueinander verhalten. Hier siehst du den Graph, das Mesh und das Material, welche du im vorherigen Schritt erstellt hast.

![BildAufbauJSON](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/0722d4b7-635b-4989-bac3-f47007967c10)

Fürs erste, sind die Ressourcen nur vorhanden. Im Laufe des Tutorials, wird sich die Datei stets verändern und erweitern, da wir neue Objekte hinzufügen und vorhandene miteinander verbinden. 

## Graph aufbauen
Um die erstellten Ressourcen im Browser anzusehen, müssen diese erstmal einen Knoten angehängt werden. 
Dafür muss im Editor ein Knoten erstellt werden. Wenn man den Graphen in den Editor reinzieht, erstellt dieser selbst einen Knoten.

![BildCreateNodeScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/15baf0ef-a8f8-4818-883d-64b774908f04)

Für die restlichen Komponenten, muss man selbst einen Knoten erstellen und die Ressourcen anhängen. Dies kann man per Drag&Drop tun. Zuerst das Mesh, dann das Material. Man kann auch alternativ per rechtsklick- add Component - ComponentMesh/ComponentMaterial die Komponenten erstellen und denen dann die gewünschten Ressourcen vom Internal-Tab anhängen.
![BildAppendResources](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/51a230f3-abb2-43e1-b141-0de3e7726858)


## Pivot
Jeder Knoten und jede Ressource hat ihren eigenen Punkt(Pivot) im Koordinatensystem. Um diesen Punkt lassen die sich bewegen, rotieren und skalieren.

![BildComponentAttributesScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/0c155834-644b-4294-b6c5-bbd359c70e49)


* Tipp: Man kann die Operationen über die Zahlenwerte bearbeiten, als auch per Tastenkombinationen ((translate(X,Y,Z+Mouse move)),(rotate),(scale)) und mit der Maus im Grapheneditor bearbeiten.

## Meshes und ihre Parameter
FUDGE bietet dir verschiedene Meshes an, die du für dein Projekt verwenden kannst.
* MeshCube -  Generates a simple cube with edges of length 1, each face consisting of two trigons
* MeshPolygon - Generates a flat polygon. All trigons share vertex 0, so careful design is required to create concave polygons. Vertex 0 is also associated with the face normal.
* MeshExtrusion - Generates an extrusion of a polygon by a series of transformations
* MeshPyramid - Generates a simple pyramid with edges at the base of length 1 and a height of 1. The sides consisting of one, the base of two trigons
* MeshQuad - Generates a simple quad with edges of length 1, the face consisting of two trigons
* MeshTerrain - A terrain spreads out in the x-z-plane, 
y is the height derived from the heightmap function. 
The terrain is always 1 in size in all dimensions,fitting into the unit-cube. Resolution determines the number of quads in x and z dimension, scale the factor applied to the x,z-coordinates passed to the heightmap function. Standard function is the simplex noise implemented with FUDGE, but another function can be given.
* MeshRelief - Generates a planar Grid and applies a Heightmap-Function to it.
* MeshRotation - Generates a rotation of a polygon around the y-axis
* MeshSphere - Generate a UV Sphere with a given number of sectors and stacks (clamped at 128*128)
* MeshSprite - Generate two quads placed back to back, the one facing in negative Z-direction is textured reversed
* MeshTorus - Generate a Torus with a given thickness and the number of major- and minor segments
(kurze Beschreibungen zu den verschiedenen Meshes und ihre Besonderheiten/Funktionen)
(Hier verweisen dass man bei Polygone mit der Tastenkombination alt+shift+arrowDown/Up Vertices hinzufügen kann)

## Materials
Shader realisieren Oberflächeneigenschaften des 3D-Objekts, wie zum Beispiel Glanz und Mattheit, Unebenheiten, Farbe und Textur. Ohne Shader können wir das Mesh im Graph gar nicht sehen. FUDGE bietet verschiedene Shader für unterschiedliche Anwendungsfälle an.

Man kann auch Bilder, Grafiken oder Texturen extern in das Projekt laden und in die Shader einbinden. Dafür legt man im Projekt einen neuen Ordner an, fügt ein Bild ein, bindet diese an eine Komponente und hängt es im Anschluss an das Mesh. 

![BildLinkHfuToShader](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/c36e099b-501d-4199-890a-dfa625adf08b)

## Lights
Die Szene benötigt Licht, damit man im Browser die Objekte sehen kann. Der Editor schaltet automatisch Licht ein, wenn er erkennt, dass im Graphen kein Licht existiert.
![BildLightIcon](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/b410d612-c167-4d74-a992-5b8f63e8c0be)

Geben wir nun unserem Quader eine Licht Komponente. Dafür wählen wir den Node aus, wo der Quader ist und rechtsklicken auf den Components-Tab im Editor. Daraufhin auf addComponents -> LightComponent um die Komponente dem Node hinzuzufügen.

![BildCreateLight](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/767a6e17-afa0-41cf-b64f-3623aa7c4cb1)

Es gibt verschiedene Arten von ComponentLight. neben den Typen, kann man auch die Farbe des Lichtes, sowie die Größe und Richtung des Lichtes verändern. Wie sich die verschiedenen Arten verhalten, kann man in der FUDGE-Wiki einsehen.

## Transform
Wenn man ein Objekt mit verschiedenen Meshes verschieben möchte, muss man jedes einzelne Mesh nacheinander bewegen. das ist natürlich mühselig. Der einfache Weg ist es, die Nodes als Children an ein ParentNode anzuhängen und diese mit ComponentTransform zu verschieben.
Erstelle hierfür einen neuen Node und ziehe die Nodes rein, die du gemeinsam verschieben möchtest. Diese werden die Children sein. Zu guter Letzt fügt man dem ParentNode die Komponente ComponentTransform hinzu.

![BildCreateParentAndTransformCompScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/4d11ff23-3868-4a6f-8383-447229d288b1)

Jetzt kann man über dem Parent, alle Children über die Komponente zusammen bewegen, skalieren und rotieren.

In der internal.json Datei kann man alle Objekte einsehen, wie diese aufgebaut sind, welche Materialien sie haben und wie sie untereinander verbunden sind. 
(Die ganze json Datei einzubinden wäre zu groß, soll ich da einfach n teil von Code nehmen und zeigen wie genau diese aufgebaut ist?)

## HTML-Datei durchgehen
Die index.html Datei ist das Kernstück des Projektes. Hier kommt nämlich alles zusammen. In der Datei kann man den Namen, der Seite umbenennen, als auch alle Verlinkungen bearbeiten und einsehen(internal.json/CustomScript/AutoViewScript). Hier ist es auch hilfreich auf die Kommentare zu achten.
Falls man zum Beispiel später im Projekt Physik benötigt, ist es notwendig, die Zeile hinterher zu unkommentieren, damit diese im Projekt eingebunden wird.
Die Fudge-Core und -Aid Library werden in der html-Datei aus dem Internet geholt. Wenn man also lokal arbeiten möchte, ist es notwendig die Library lokal anzulegen und den Pfad in der Datei zu ändern.
Das Dialog-Element ist am Start notwendig, damit Audio-Elemente(falls man diese eingebaut hat) gestarten werden können und die Maus-Position im Browser, bei Interaktion, gelocked werden kann. Man kann das also wie eine Art "Start"-Knopf sehen. 

## Autoview-Script
Das AutoView-Script ermöglicht das Einsehen des Graphen im Internetbrowser. Da wir selber im Projekt noch keine Kamera aufgebaut haben, stellt das Skript selbst eine Orbit-Kamera in die Szene, wirft den Graphen auf das Canvas-Element im Browser und gibt uns somit die Möglichkeit, unser Projekt live zu begutachten.
Folgende Tastenkürzel sind hilfreich für die Navigation im AutoView:
| Interaction                       | Function                                             |
| ----------------------------------|:----------------------------------------------------:|
| left click                        | setting the point of rotation                        |
| alt + left click                  | change viewing direction from point of rotation      |
| right click+mouse movement/right click(+shift)+Q/E/A/D   | change viewing direction from Camera viewpoint       |
| mouse wheel/right click+W/S       | zoom in/out                                          |
| alt + right click + mousemovement | zoom in/out                                          |


### Aufbau Autoview-Script
Das Script dient lediglich nur als eine Art "Startup". Es zeigt den Graph an, welcher in der HTML-Datei angegeben wird, spielt die Sounds ab, falls welche in der Szene existieren und fügt eine Orbit Kamera hinzu.
Es wird nicht empfohlen, dieses Script zu erweitern. Stattdessen verwende die Zeilen als Schablone um ein Teil der Funktionalitäten in deinen Code zu implementieren, da das Script im Laufe des Projektes für dich obsolet wird.


## Coding
### Hinweise
* Fürs weitere Coding wird TypeScript empfohlen, um gängige Fehler die bei reinem JavaScript passieren, zu vermeiden.
* WICHTIG: Die d.ts Datei im Subfolder @types MUSS mit der aktuellen FUDGE Version übereinstimmen, damit der TypeScript-Compiler dir die vollständige Unterstützung bieten kann
* Im Laufe des Projektes können weitere d.ts Dateien auftauchen, um weitere Hilfestellung geben zu können(Falls du mit FUDGE-NET, etc. arbeiten möchtest).
* die tsconfig Datei gibt dem Compiler Anweisungen, wie er deinen geschrieben Code zu kompilieren hat.
* Zu beachten gilt, dass all dein Code beim Kompilieren in **Script.js** im Build Ordner landet.
### Main.ts
Im Script Ordner deines Projektes befinden sich 2 Ordner: Build und Source. im Build landet all dein kompilierter Code in Script.js.
In diesem Script befindet sich erstmals nur die Warnung, die du immer beim Starten des Projektes in der Browserkonsole siehst.

![BildErrorLogJSScaled](https://github.com/JirkaDellOro/FudgeTutorial/assets/101626054/8e1be273-7a9b-41eb-9bb9-0acada6104c9)

Im Source Ordner befindet sich neben der tsconfig Datei und dem @types Ordner nun 2 .ts Dateien: CustomComponentScript und Main.
das CustomComponentScript heben wir uns für später auf. werfen wir erstmal einen Blick auf Main.ts.

```
namespace Script {
  import ƒ = FudgeCore;
  ƒ.Debug.info("Main Program Template running!");

  let viewport: ƒ.Viewport;
  document.addEventListener("interactiveViewportStarted", <EventListener>start);

  function start(_event: CustomEvent): void {
    viewport = _event.detail;

    ƒ.Loop.addEventListener(ƒ.EVENT.LOOP_FRAME, update);
    // ƒ.Loop.start();  // start the game loop to continously draw the viewport, update the audiosystem and drive the physics i/a
  }

  function update(_event: Event): void {
    // ƒ.Physics.simulate();  // if physics is included and used
    viewport.draw();
    ƒ.AudioManager.default.update();
  }
}

```

Fürs erste steht da nicht viel drin. Wie wir dann mit Loop/Update arbeiten, wird in den folgenden Kapitel erklärt. Schauen wir erstmal, dass wir die Warnung aus der Konsole loswerden. Dafür builden wir einfach Main.ts das erste mal über die Entwicklungsumgebung(VSCode = CTRL+Shift+B - npm:build task).
Nachdem dies abgeschlossen ist, sollte die Script.js Datei so aussehen:
[BildScriptJsAfter]
## Manipulation

## Loop

The loop, also game-loop, is the heart of applications that rely on frequent rendering of scenes to create moving visuals. That is not the case for all games, but many. The loop dispatches a LOOP_FRAME event with every beat to all registered consumers. The desired framerate is adjustable and can be based on different time instances. The default setup is tying the framerate to the browsers animation-request functionality and base the timing on Time.game.

## Events

## Arten von Manipulation

## Component-Script

## Interaction

## Control

## Time

FUDGE supports multiple and scalable times. Mostly used are the built in game-time and real-time. Realtime is the time of the system running FUDGE and cannot be manipulated. The game-time on the other hand may be slowed down or sped up, set or reset. All time dependent functionality referring to game-time thus reacts accordingly. Creators may define more time-instances as desired. The class Time is a fundamental class to use in FUDGE.

## Audio
