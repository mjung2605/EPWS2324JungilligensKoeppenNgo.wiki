## PoC 1: Lineare Zeitmechanik für den Spielablauf

* **Beschreibung**: Implementierung einer linearen Zeitmechanik, in der alle Parameter ihre Zustände ändern und Ihre Auswirkungen ausüben (Einkommen, Reifeprozess, Lebenszyklen der Tiere).

* **Exit-Kriterium**: Die Zeitslots verlaufen zeitlich fortschreitend ordnungsgemäß nacheinander ab. 

* **Fail-Kriterium**: Das Spiel verläuft nicht linear nach vorne oder es gibt unerwünschte Bugs/Zeitsprünge.

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.


## PoC 2: Interaktive Entscheidungs-Mechanik mit visuell erkennbarem Einfluss auf festgelegte Parameter

* **Beschreibung**: Implementierung einer interaktiven Entscheidungs-Mechanik, die den Spielern erlaubt, verschiedene Entscheidungsoptionen zu erkunden und die Auswirkungen ihrer Entscheidungen auf den Bauernhof zu verstehen. Jede Entscheidung führt zu einer Steigerung oder Minderung eines oder mehrerer Parameter (Kapital, Umweltfaktoren).

* **Exit-Kriterium**: Dem Spieler wird eine Entscheidung mit zwei Antwortmöglichkeiten im Interface mit einer textuellen Beschreibung angezeigt. Eine der Antwortmöglichkeiten kann ausgewählt werden und hat vorher definierte Auswirkungen auf bestimmte Hof-Parameter (Steigerung oder Senkung der Werte). Die Änderung soll visuell in Form der Parameter-Icon-Farbe und -Füllung erkenntlich sein. Die Auswirkungen sollen dem Spieler (durch Text) grob umrissen werden.

* **Fail-Kriterium**: Die fortlaufenden Entscheidungen beeinflussen die Parameter nicht oder fehlerhaft. Beispiel: Der Verkauf einer Maschine führt zu Geldverlust.

* **Fallback**: Überprüfung der programmierten Funktionen für die Berechnung der Parameterwerte (-änderungen) sowie Sicherstellung einer korrekten Kopplung im Code zwischen Parameterwert und UI-Anzeige (Parameter-Icons, Assets)

## PoC 3: persistente Speicherung der Parameterwerte (& evtl. "Farm-States")

* **Beschreibung**: Dem Spieler ist es möglich, mehrere Entscheidungen hintereinander durchzuführen 

* **Exit-Kriterium**: Bei der Auswahl einer Entscheidung werden die Parameter entsprechend der definierten Entscheidungs-Auswirkungen geändert, im Speicher sowie visuell. Der Erfolg der fortlaufenden Entscheidungen zeichnet sich dadurch aus, dass die Werteänderungen fortlaufend gespeichert werden und nicht z.B. bei einer neuen Entscheidung wieder auf den Ausgangswert zurückgesetzt werden.

* **Fail-Kriterium**: Die Parameteränderungen 

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.