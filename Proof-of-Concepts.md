## PoC 1: Umweltauswirkungen veranschaulichen

* **Beschreibung**: Entwicklung eines Prototyps, der die Auswirkungen von Umweltfaktoren wie Dürre, Starkregen und Temperaturschwankungen auf die Felder, Tiere und Pflanzen im Spiel simuliert.

* **Exit-Kriterium**: Realistische Darstellung der Umweltauswirkungen entsprechend den definierten Parametern.

* **Fail-Kriterium**: Unlogische Darstellung der Umweltwirkungen (Bespws. Verschmutzung des Grundwassers durch zu viel Geld)

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.


## PoC 2: Lineare Zeitmechanik für den Spielablauf

* **Beschreibung**: Implementierung einer linearen Zeitmechanik, in der alle Parameter ihre Zustände ändern und Ihre Auswirkungen ausüben (Einkommen, Reifeprozess, Lebenszyklen der Tiere).

* **Exit-Kriterium**: Die Zeitslots verlaufen zeitlich fortschreitend Ordnungsgemäß nacheinander ab.

* **Fail-Kriterium**: Das Spiel verläuft nicht linear nach vorne oder es gibt unerwünschte Bugs/Zeitsprünge.

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.


## PoC 3: Interaktive Entscheidungsbaum-Mechanik

* **Beschreibung**: Implementierung einer interaktiven Entscheidungsbaum-Mechanik, die den Spielern erlaubt, verschiedene Entscheidungsoptionen zu erkunden und die Auswirkungen ihrer Entscheidungen auf den Bauernhof zu verstehen. Jede Entscheidung führt zu einer Steigerung oder Minderung der Parameter (Kapital, Umweltfaktoren)

* **Exit-Kriterium**: Es ist ein Spieldurchlauf mit mindestens 6 durchgeührten Entscheidungen möglich

* **Fail-Kriterium**: Die Entscheidungen beeinflussen die Parameter nicht.

* **Fallback**: Untersuchung und Diagnose des Codes für die Fehlerbehebung.