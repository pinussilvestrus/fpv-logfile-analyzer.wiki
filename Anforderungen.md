# Abstract des Projekts
Die Verbesserung der Energieeffizienz ist ein Nachhaltigkeitsziel im Rahmen der SDG (9.4.1). Die Zielerreichung basiert sowohl auf technischen Maßnahmen als auch auf Verhaltensänderungen. Hochschulen können das Thema „Energieeffizienz“ in allen Handlungsfeldern: Lehre und Forschung, beim Betrieb der Hochschule sowie bei Transferaktivitäten (Third Mission) adressieren, wobei die einzelnen Handlungsfelder einander bedingen. 
Am Beispiel der Steigerung des Übergangs von individuellen Arbeitsplatzrechnern zu virtuellen Maschinen wird die Methodik zur Ermittlung der Energieeffizienz erläutert sowie die Ergebnisse vorgestellt. Im Ergebnis werden Berechnungen zu erreichbaren Einsparpotentialen vorgenommen. Das gewählte Fallbeispiel aus dem Handlungsfeld „Hochschulbetrieb“ soll auch Eingang finden in Praktika bei Studierenden der Automatisierungstechnik und Informatik, beim Orientierungsstudium sowie für weitere Team- und Projektarbeiten (Handlungsfeld: Lehre). 
Im Speziellen wird ein Vergleich zwischen Ausgangszustand (physische Arbeitsplatzrechner) und neuem Zustand (Virtualisierung des Arbeitsrechners und Übertragung der Rechenleistung in die Serverräume) angestrebt. Hierfür werden verschiedene Messungen vorgenommen und die Ergebnissein einem eigens implementierten Analysetool ausgewertet. Dieses kann als Grundlage für eine automatisierte Berechnung von Energieeinsparpotentialen, beispielsweise für den Einsatz imLehrbetrieb, dienen.

# Ziele des Projekt
* Ermittlung/ Abschätzung des Ausgangszustandes (wie hoch war Energieverbrauch im Ausgangszustand in den Laboren des FB AI (oder Gesamthochschule))
* Berechnungen der theoretischen Einsparpotentiale (untere Berücksichtigung zusätzlicher Aufwendungen im Rechenzentrum)
* Auswertung der Aufzeichnungen des derzeitigen Verbrauch
* Abschätzung zukünftiger Potentiale
* Konzept (und Umsetzung) zur zukünftigen Datenerfassung und Auswertung der Energieeinsparpotentiale

Als Grundlage für die Auswertung des Energieverbrauchs wurde innerhalb des Projektes eine Software-Anwendung konzipiert und umgesetzt. Grundlegend sollen folgende Anforderungen integriert werden:

* Verarbeitung der aus dem Messsystem generierten Log-Dateien
* Ermittlung verschiedener Kenngrößen einzelner Messungen auf Grundlage der in den Log-Dateien befindlichen Messdaten
* Auswertung der einzelnen Messszenarien auf Grundlage der einzelnen Kenngrößen
* Berechnung der Energieeinsparpotenziale

Grundlage des Auswertungssystems waren die in der Durchführung erhaltenen Log-Dateien. In diesen wurde sukzessive der Energieverbrauch des zu messenden Gerätes abgespeichert. Der Aufbau einer solchen Datei wird beispielhaft in der nachfolgenden Abbildung dargestellt. Entscheidend sind hier die Einträge für den gesamten Energieverbrauch zum jeweiligen Zeitpunkt und die aktuell gemessene Leistung. Generell sollte jede Messung in eine einzelne Log-Datei gespeichert werden, bestehend aus einer Reihe von Einträgen. Der Gesamtverbrauch der Messung kann somit im letzten Eintrag der Datei ermittelt werden. Diese Informationen können nun genutzt werden, um die Auswertungen vorzunehmen.

![image](https://user-images.githubusercontent.com/9433996/41779995-bfed77ec-7633-11e8-9881-d9e08c412bde.png)
