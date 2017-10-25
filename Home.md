Welcome to the portfolio_info_fd1 wiki!

# Scratch

Thema: Breitensuche

Vorwissen:
Algorithmus
Prozedurale Programme (Python/TigerJython)
Kontrollstrukturen
Datentypen / Arrays
Unterprogramme / modularer Aufbau
Rekursion
Graph

--- jo ---
Grobes Vorgehen
Graph <-> adjacency matrix oder adjacency list … ich würde die matrix bevorzugen.
Beide Richtungen sollte man zeichnen können.
Knoten und ihre Nachbarn <-> wie kann man das aus der liste/ matrix ablesen. Bzw durch ein Programm bestimmen.
Breitensuche in Worten:
Markiere Startposition grau
Ist die gesuchte Position grau?
Markiere alle grauen Knoten schwarz
Markiere alle Nachbarn von schwarzen Knoten grau
Wiederhole ab dem 2. Schritt.


Wir brauchen viele Graphen als Beispiel. Tikz liefert da eine Möglichkeit diese zeichnen zu lassen. Ich kann leider keine Bilder einfügen.. Habe dir aber mal ein Beispiel geschickt.

Ich habe auch einen kleinen code in python programmiert… einfach um den Algorithmus auszuprobieren… der Code ist nicht sehr schön :D Ich habe ihn auch an das Mail gehängt.



Grundbegriffe: Graph, Knoten, Kanten
Graph <-> Matrix (Darstellung im Computer)
Aufzeigen: M, M^T
Definition+Einlesen von csv
Nachbarn von einem Knoten bestimmen: von Hand, dann programmieren
Allgemein: Anwendungen aufzeigen

Algorithmus:
Zuerst Schüler selber überlegen/entwickeln lassen
Am Schluss Algorithmus aufzeigen
formal
Anhand von einem Graphen Schritt für Schritt Zwischenergebnisse zeigen (schwarze/graue/weisse Knoten)
Programmieren (True/False für Erreichbarkeit)




Beispielgraph:

\begin{tikzpicture}[->,>=stealth',shorten >=1pt,auto,node distance=2.8cm,
                    semithick, style=circle]
  \tikzstyle{wstate}=[fill=white,text=black,draw=black]
  \tikzstyle{gstate}=[fill=gray,text=black,draw=black]
  \tikzstyle{bstate}=[fill=black,text=white,draw=black]
  
  \node[wstate]         (0)                    {$0$};
  \node[wstate]         (1) [below left of=0] {$1$};
  \node[wstate]         (2) [below right of=1] {$2$};
  \node[wstate]         (3)  [right of=0] {$3$};
  \node[wstate]         (4) [ right of=2]       {$4$};
  \node[wstate]         (5) [above right of=4]    {$5$};

  \path (0) edge    [bend right]        node {} (1)
                edge           node {} (3)
        (1)     edge [bend right]    node {} (2)       
        (2)     edge     node {} (4)
        (3)     edge    [bend right]          node {} (2)
        (4)     edge node {} (3)
         (5)     edge [bend left] node {} (4);

\end{tikzpicture}





Anwendungen: kürzester Weg von A nach B (z.B. ÖV Reise mit wenigsten Stationen/Umsteigen, kürzester Weg auf Strassengrid in NewYork etc. (Grid da keine gewichteten Kanten)), Social Networks, ...

Literatur:
Thomas H. Cormen: Algorithmen - Eine Einführung
...

Fachbegriffe (Reihenfolge!), Vorwissen (vorhandenes, zu aktivierendes)
Concept Map
Sequenzierung des Unterrichtsstoffes

Lernziele nach dem Zielebenenmodell
Leitidee: Bezug zur Allgemeinen Bildung, Algorithmisches Denken
Graphen zentral/wichtig, viele Probleme können mit Graphen modelliert und mit entsprechenden Graphenalgorithmen gelöst werden
Darum: Breitensuche als Graphenalgorithmus untersuchen
Dispositionsziele:
Die SuS wissen, dass man mit gewisse Probleme mit Hilfe von Graphen modellieren und mit Graphenalgorithmen lösen kann. Sie können Probleme analysieren und beurteilen, ob sie mit Hilfe von einer Breitensuche in einem Graphen gelöst werden können
...
Operationalisierte Lernziele:
Die SuS können die Funktionsweise einer Breitensuche in einem Graphen beschreiben
Die SuS können für ein gegebenes Problem Breitensuche in einem Graphen anwenden
Die SuS können ein gegebenes Problem mit einem Graphen modellieren und mittels Breitensuche eine Lösung finden (evtl. spezifischer)
Die SuS können die Breitensuche in TigerJython implementieren
Die SuS können die Laufzeit einer Breitensuche beurteilen (sofern O notation bekannt…)
Die SuS können den Speicherbedarf der Breitensuche beurteilen
…

Lernzielgraph -> Unterrichtssequenz


Methoden: IU, Advance Organizer, IU+, Zusammenfassung


Zentrale Begriffe:
Graph: Knoten, Kanten, gerichtet, ungerichtet
Repräsentationen: Adjazenzmatrix, Arrays/Listen
Algorithmus, Graphenalgorithmus, Grap-Traversierung, Breitensuche, Laufzeit, Speicherbedarf
Kontrollstrukturen (while/for Loop), Unterprogramm/Methodenaufruf


Breitensuche: Einführung Algorithmus
Graph aufzeigen
Frage: ausgehend von Knoten A, ist es möglich Knoten B zu erreichen?
Wie kann diese Frage beantwortet werden?
Intuitiv: von A starten und ein paar Wege ausprobieren die zu B führen könnten
Bei einem kleinen Graphen kann ein Mensch die Frage oft visuell beantworten
Ein Rechner kann dies nicht - wie kann man vorgehen?
→ es braucht einen Algorithmus für ein strukturiertes Vorgehen
SuS sollen Vorgehen überlegen
Es braucht ein Vorgehen bei dem nicht brute force alle möglichen wege im Graphen aufgezeigt werden - wir suchen einen Weg zu einem bestimmten Knoten
Das Vorgehen sollte so formuliert sein, dass es für verschiedene Knoten wiederholt werden kann
Idealerweise sollen Knoten nicht mehrmals abgearbeitet werden, damit nur minimale Arbeit geleistet werden muss
Präsentation Algorithmus:
Konzept
Pseudocode
Programmieraufgabe (erreichbar True/False)
Analyse des Algorithmus:
Laufzeit (in Bezug auf Anzahl Kanten und Knoten)
Speicherbedarf

Beispiel: z.B. Strassengrid/ÖV Netzwerk
Generelle Frage: kann man von Punkt A aus Punkt B erreichen?
1. Aufgabe: überlegen, wie die Situation mit einem Graphen modelliert werden kann (gerichtet! (z.B. für Einbahnstrassen-/Tramlinien etc.)
Aufzeigen wieso Brute Force nicht sinnvoll ist (alle möglichen Wege versuchen irgendwie aufzuzählen)
2. Aufgabe: Graphen als Adjazenzmatrix repräsentieren und einlesen
3. Aufgabe: vorher entwickeltes Programm benutzen um für verschiedene Start- und Endpunkte zu beurteilen, ob der Endpunkt vom Startpunkt aus erreicht werden kann
4. Aufgabe: eine Kante wird entfernt (z.B. wegen Strassenbaustelle): wie wirkt sich das auf das vorherige Resultat aus?

Neu: Frage nach der Distanz
Wie kann der bisher entwickelte Algorithmus angepasst werden, um nicht nur aussagen zu können, ob ein Knoten erreichbar ist, sondern wie lange der Weg dazu ist (z.B. wieviele Kreuzungen, wieviele Stationen, etc.)
Erläuterung, wieso die gefundene Distanz immer die Kürzeste ist
Programm erweitern um Distanz auszugeben, falls Knoten gefunden wurde

Neu: Frage nach dem Weg
Erweiterung Algorithmus, um nicht nur kürzeste Distanz, sondern auch Weg von A nach B zu bestimmen
Programm erweitern um Weg auszugeben

Advanced: Breitensuche produziert einen Baum
Breitensuche ohne Zielknoten, damit der Baum konstruiert werden kann
Damit wären alle weiteren Anfragen nach kürzesten Wegen zu Zielknoten schnell beantwortet
Evtl. Ausblick auf gewichtete Graphen, Algorithmus von Dijkstra


Weitere Anwendung:
Soziale Netzwerke
Modellierung als Graph (ungerichtet)
Gibt es irgendeine eine Verbindung von Person A zu Person B?
Welche “Distanz” liegt zwischen Person A und B (bwz. über wieviele Personen kennen sie sich)
Über welche Personen ist Person A mit Person B verbunden?
Friend Suggestion für Person A: nächste Person finden die nicht mit A aber mit Freunden von A befreundet ist

