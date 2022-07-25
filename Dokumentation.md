# Dokumentation Projekt PlantPowerdProgrammers

## Idee/Motivation des Projektes
Nach dem Finden einer interessanten [Govdata Datei](https://www.govdata.de/web/guest/suchen/-/details/baeume) über geschütze Bäume in Chemnitz, war es das Ziel diese Auszuwerten.
Es sollte die Anzahl und Häufigkeit der verschiedenen Baumarten/-gattungen ermittelt und graphisch auf einer Karte dargestellt werden. 
Zudem sollten ältesten Bäumen herausgesucht (nach Pflanzdatum geordnet) sowie die Anzahl der Bäume pro Jahr in einem Diagramm dargestellt werden. 
Außerdem war der Bereich mit den ältesten 50 Bäumen gesucht (Historischer Baumstadtkern von Chemnitz). Dazu war der Mittelpunkt des Kreisen sowie ein Radius bzw. der Abstand zum am weitesten enferntesten alten Baum gesucht. Auch dieser Bereich sollte auf eienr Karte abgebildet werden.

## Aufteilung der Aufgaben
Die Aufgaben wurden ausformuliert und wie folgt aufgeteilt:

Sortierung und Zählung:
- Sortierung und Tabellarische Auflistung aller Baumgattungen/-arten (lat. Name)
- Sortierung nach Pflanzdatum
- Zählung der Gattungen/ Arten

Darstellung auf Karte und Diagramm
- Darstellung der Gattungen auf je einer Karte
- Darstellung der Pflanzdaten in einem Diagramm (Anzahl/Jahr)
- Darstellung der 50 ältesten Bäume auf einer Karte

Koordinatenberechnung
- Bereich der ältesten 50 Bäume ermitteln (Mittelpunkt/ Umkreis)

Zur Übersichtlichkeit wurden die Aufgaben in der [Readme-Datei](https://github.com/matthias-kemter/Projekt-PlantPowerdProgrammers/#readme) anders dargestellt und in der [Notizen-Datei](https://github.com/matthias-kemter/Projekt-PlantPowerdProgrammers/blob/main/Notizen.JPG) auf die Mitarbeiter sinnvoll aufgeteilt. Auf die Aufteilung von Maintainer und Developer wurde aufgrund der Aufgaben und Kenntnisbereiche der einzelnen Mitarbieter nicht sehr geachtet.

## Programmierung und Implementierung
### Kommentare und UML-Diagrammm
Um die Programmcode verständlicher zu machen wurde so  gut wie mölgich Kommentare geschrieben, welche bei der Projektbetrachtung helfen sollten. Unser [UML-Diagramm](https://user-images.githubusercontent.com/104350702/180891482-49b9f253-7e7c-4cbb-9f1c-ea0a8cc65cce.png) zeigt die angedachten Klassen und Vererbungen.

### Liste statt Array 
Als Speichermethode der Daten aus der `CSV-Datei` haben wir uns für eine Liste entschieden. Auch wenn das Sortieren mit einem Array leichter wäre, ist das Einlesen der einzelnen Zeilen und das dynamische Verändern der Listenlänge durch eine unterschiedlich große `CSV-Datei` `(Neu.Csv/baueme_kurz10.csv/... siehe oben)` praktischer.

### Rechnen
Für das Rechen mit Koordinaten wurde der Einfachheit halber die Erdkrümmung nicht beachtet und die Zahlen als `double` ausgewertet. Um den Mittelpunkt der 50 ältesten Bäume zu bestimmen wurde das arthimetrische Mittel der `Y_Koordinate` des nördlichsten und südlichsten Baums (`midns`) und das arthimetrische Mittel der `X_Koordinate` mit dem westlichsetn und südlichsten Baum (`midwe`) bestimmt . So konnten die Mittlere X und Y-Koordinate bestimmt werden, die den Mittelpunkt angeben. Der Abstand des Umkreises des Bereiches der ältesten Bäume wurde zu jeden alten Baum berechnet mit `wurzel((b1−a1)^2+(b2−a2)^2)` (Satz des Pythagoras) und mit den bereits existierenden Abständen verglichen. Der größte Abstand  ist der `abstand` zum Mittelpunkt in des Radius alle alten Bäume sind.

### Warum haben wir Quicksort gewählt?
Die Quicksort-Methode wurde wegen der Geschwindigkeit und Effizients bei großen Datensetzen gewählt. Beim testen und häufigen ausführen ist einen schnelle Ausführung vom Vorteil (und es schont die Frustration des Entwicklers). Zudem ist die Quicksort-Methode einfach zu implementieren und stehen viele hilfreiche Tipps im Internet zu finden.

## Testen
### Mehrere CSV-Dateien 
Im Laufe des Projektes wurden mehrere CSV-Datein erstellt (Anzahl der Bäume: 1,10,100,500, alle [ca.50000]) um die Übersichtliche Terminalausgabe zu realisieren, bei Fehlern den fehlerbehafteten Baum schneller zu finden oder zum Beispiel das Sortieren und die Eingabewerte auch manuell zu prüfen.

### Testmethoden
Viele Tests sind im Laufe der Projekterstellung implizit erfolgt. Das Vorgehen beim Testen ist ein manuelles testen durch eigene Testmethoden wie  `tests.CheckIfAscending(BaumListe)` (richtige Reihenfolge) oder `System.Console.WriteLine("### {0} ###",bc); //Ausgabenummer`(Anzahl der Ausgegeben Elemente). Durch Trial and Error wurden viele Features implementiert (einlesen Csv/korrekte Ausgabe der `override ToString()`). Für das Sortieren in aufsteigender Reihenfolge und die Berechnung des Abstandes in der Umkreis Klasse wurden Testmethoden wie` public void CheckAbstand ()` implementiert, die durch eine hinreichende Prüfung des Soll und Ist Standes eine Aussage ermöglichen, über das Ergebnis des Tests.
Liste-Testmethoden:
- `CheckIfAscending(BaumListe)` zur Kontrolle der Reihenfolge
- `public void CheckAbstand ()` zur Kontrolle der Abstands-Methode
Liste -Test und Überprüfungshilfen:
- `int bc` zur Kontrolle der Anzahl der ausgegeben Elemente
- `IndexOutOfRangeException` zur Fehlerausgabe bei nicht passenden Wert
- weitere bereits gelöschte Ausgeben für die Fehlerfindung in der Sortierung

## Projektprobleme und Projektarbeitauswertung

### Allgemeine Probleme
Die Problem, das wir erst 2 Wochen nach eigentlichen Projektbeginn gestarten haben, hat sich trotz, dass wir die Aufgaben und das Projekt neu besprechen mussten schnell geklärt.

### Aufgabenprobleme in Verbindung mit c#
Beim Bearbeiten der Aufgabenstellung ist die uns die eigentliche Komplexität der Aufgaben aufgefallen. So könnte das darstellen auf Karte und Diagramm aus unten aufgeführten Gründen nicht realisiert werden. Dafür haben fehlerhafte Bäume in der CSV-Datei dem entsprechend mehr Zeit eingenommen. Auch wird Mittelpunktwert und Abstandswert für den Umkreis mit Null ausgegeben, was ein ungeklärter Fehler blieb.
Probleme bei der Sortierung ergaben sich auch bei der Einbettung der Liste zum Beispiel bei vergessen von `static` oder der Übernahme der Liste von `Baeume` zu `Sortieren`.

### Probleme beim Einlesen 
Bei dem Einlesen der Dateien aus der `CSV-Datei` sind wir auf einige Hürden gestoßen. Zum einen wird die `Baumart` mit dem lateinischen und deutschen Namen angegeben, diese sind durch ein Komma getrennt, was dazu führt, dass man zwei getrennte Einträge erhält. Des weiteren ist die `Baumnummer` nicht immer eine ganze Zahl, sondern wird manchmal mit einem Buchstaben ergänzt. Bei manchen Bäumen ist das `Pflanzdatum` unbekannt bzw. nicht vorhanden, deshalb haben wir uns für einen default Wert von 9999 entschieden.

### Sortierte Liste als CSV-Datei

Bei der Erstellung der `CSV-Datei` habe ich es nicht geschafft, die einzelnen Baumeinträge zu formatieren bzw. Voneinander zu trennen. 
Mit der File.WriteAllLines Methode ist es mir zwar möglich, die einzelnen Einträge nach und nach in die `CSV-Datei` zu schreiben, allerdings finde ich keine Möglichkeit zwischen den einzelnen individuellen Bäumen (mit den jeweiligen Properties `X_Koordinate,…`)  einen Stopp zu setzen um eine Leerzeile einzufügen.
Somit ist man nichtmehr durch das Terminal beschränkt, sondern hat (wenn auch mit einigem Aufwand beim lesen der erstellten `CSV-Datei`) die Möglichkeit alle Bäume von alt bis neu anzeigen zu lassen.
Außerdem werden nicht alle Bäume in der CSV-Datei ausgegeben (nur 466). Woran das liegt haben wir nicht gefunden. Wir haben zwei Vermutungen. Entweder liegt es an der Speicherkapazität von der Liste, oder an einem `OutOfRange Exception`, der bei dem Füllen der Liste mit den Einträgen aus der `CSV-Datei` auftritt.

### Map und Diagramm Plot
Um außerhalb des Terminals einen Plot erzeugen zu können benötigt man in Visual Studio die Windows Forms. Mithilfe der `GMap-Bibliothek` ist es möglich, die `Latituden Position` und `Longituden Position` eines Baumes in einer Karte mit einem Pin zu markieren. Allerdings fehlte die Zeit, die Projektstruktur von Visual Studio Code auf Visual Studio zu übertragen und somit von einer `Terminal-Anwendung` auf eine `Windows-Forms-Anwendung` zu wechseln.

### Positives
Obwohl bei der Projektplanung auf Maintainer- und Developerrollen verzichtet wurde konnte die Arbeit gerecht und effektiv aufgeteilt werden. Eine offene und direkte Kommunikation und Abstimmung durch Issues, Chatnachrichten bzw. Anrufen und Treffen haben ein zielstrebiges Arbeiten ermöglicht.
Eine Reevaluation von Features war durch eine dynamische und flexible Arbeitsweise stets möglich.

----------------------------
_Fun-Fact: Der älteste geschütze Baum in Chemnitz befindet sich auf Nordufer des Schlossteiches._