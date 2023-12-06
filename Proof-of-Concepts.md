## PoC 1: Umweltauswirkungen veranschaulichen

* **Beschreibung**: Entwicklung eines Prototyps, der die Auswirkungen von Umweltfaktoren wie Dürre, Starkregen und Temperaturschwankungen auf die Felder, Tiere und Pflanzen im Spiel simuliert und visuell veranschaulicht.

* **Exit-Kriterium**: Realistische Darstellung der Umweltauswirkungen entsprechend den definierten, sich verändernden Parametern.

* **Fail-Kriterium**: Unlogische Darstellung der Umweltwirkungen (z.B. Verschmutzung des Grundwassers durch zu viel Geld)

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.


## PoC 2: Lineare Zeitmechanik für den Spielablauf

* **Beschreibung**: Implementierung einer linearen Zeitmechanik, in der alle Parameter ihre Zustände ändern und Ihre Auswirkungen ausüben (Einkommen, Reifeprozess, Lebenszyklen der Tiere).

* **Exit-Kriterium**: Die Zeitslots verlaufen zeitlich fortschreitend ordnungsgemäß nacheinander ab. 

* **Fail-Kriterium**: Das Spiel verläuft nicht linear nach vorne oder es gibt unerwünschte Bugs/Zeitsprünge.

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.


## PoC 3: Interaktive Entscheidungs-Mechanik mit Einfluss auf festgelegte Parameter

* **Beschreibung**: Implementierung einer interaktiven Entscheidungs-Mechanik, die den Spielern erlaubt, verschiedene Entscheidungsoptionen zu erkunden und die Auswirkungen ihrer Entscheidungen auf den Bauernhof zu verstehen. Jede Entscheidung führt zu einer Steigerung oder Minderung der Parameter (Kapital, Umweltfaktoren)

* **Exit-Kriterium**: Es ist ein Spieldurchlauf mit mindestens 6 erfolgreich nacheinander ausgeführten Entscheidungen möglich. Erfolgreich bedeutet hier, dass der Spieler ein Szenario geschildert bekommt und zwei Auswahlmöglichkeiten zu Verfügung hat. Beide Entscheidungen wirken sich unterschiedlich auf die definierten Hof-Parameter aus. Bei der Auswahl einer Entscheidung werden die Parameter entsprechend der definierten Entscheidungs-Auswirkungen geändert, im Speicher sowie visuell. Der Erfolg der fortlaufenden Entscheidungen zeichnet sich dadurch aus, dass die Werteänderungen fortlaufend gespeichert werden und nicht z.B. bei einer neuen Entscheidung wieder auf den Ausgangswert zurückgesetzt werden.

* **Fail-Kriterium**: Die fortlaufenden Entscheidungen beeinflussen die Parameter nicht oder fehlerhaft. Beispiel: Der Verkauf einer Maschine führt zu Geldverlust. Die Parameteränderung setzt sich nach jeder Entscheidung zurück

* **Fallback**: Überprüfung der programmierten Funktionen für die Berechnung der Parameterwerte (-änderungen) sowie Sicherstellung einer korrekten Kopplung im Code zwischen Entscheidung und Parameteränderung sowie sicheres Überschreiben der Daten.