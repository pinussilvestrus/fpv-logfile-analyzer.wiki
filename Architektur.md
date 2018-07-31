## Grundlegende Frontend-Architektur

Grundsätzlich gilt: für die Arbeit an diesem Projekt sollte ein grundsätzliches Verständnis von Node.js und Express.js bestehen. Die Architektur der Web-Anwendung ist auf Basis eines MVC-Patterns mithilfe von Express.js und Handlebars.js (siehe vorhergehendes [Kapitel](https://github.com/pinussilvestrus/fpv-logfile-analyzer/wiki/genutzte-Frameworks) für mehrere Informationen). Ein hilfreiches Tutorial findet man [hier](http://techsideonline.com/express-js-handlebars/).

Das [MVC-Pattern](https://de.wikipedia.org/wiki/Model_View_Controller) gliedert sich Klassischerweise in **M**odel, **V**iew und **C**ontroller. Die Models finden sich im Unterordner `/models`. Die hier genutzte Datenbank ist [MongoDB](https://www.mongodb.com/) als nichtrelationelle Datenbank. Die Models geben mithilfe ihres Schemas genau vor, welche Daten persistiert werden. In dieser Anwendung gibt es momentan drei Models: `Measurements` (zur Speicherung der Messungen), `Calculations` (zur Speicherung der Berechnungs-Parameter) und `Users` (zur einfachen Nutzerverwaltung). Die gegenwärtige Berechnungsgrundlage findet sich [hier](https://docs.google.com/document/d/1SF0vrBLKHBzJuAh-gRYZQlBSp0ckI7uhUETIqqISL3M/edit#), der Zugriff kann auf Anfrage erhoben werden.

Der View wird mithilfe von Handlebars.js bewerkstelligt. Die nötigen Templates findet sich im Unterordner `/views`. Dazu gehört der Unterordner `/public`, wo CSS-Stylesheets und JS-Skripte platziert werden. Dieser Ordner für nach Start der Node.js-Anwendung statisch ausgeliefert (vgl. Abschnitt [Installation](https://github.com/pinussilvestrus/fpv-logfile-analyzer/wiki/Installation-und-Benutzung)). 

Der View wird innerhalb der Controller instanziiert. Diese finden sich im Unterordner `/controllers`

## Analyse-Skript

todo: Berechnungsschema, Funktionen etc.