Die vorliegende Web-Anwendung verwendet eine Reihe von Open-Source Frameworks zur Erstellung von responsiven Web-Anwendungen. Über die genaue Architektur wird auf das folgende [Kapitel](https://github.com/pinussilvestrus/fpv-logfile-analyzer/wiki/Architektur) verwiesen. Die genutzten Node-JS-Bibliotheken können in der [package.json](https://github.com/pinussilvestrus/fpv-logfile-analyzer/blob/master/package.json) überprüft werden. Grundsätzlich werden folgende Frameworks verwendet (siehe Links für detaillierte Dokumentationen):

* [Node.js](https://nodejs.org/en/) - eine Javascript Runtime
* [Bootstrap](https://getbootstrap.com/) - ein CSS/JS-Frameworks für Web-Anwendungen (Frontend)
* [Express.js](http://expressjs.com/de/) - ein JS-Framework für Web-Anwendungen (Backend)
* [jQuery](https://jquery.com/) - ein JS-Framework als Sammlung für Browser-Skripte
* [MongoDB](https://www.mongodb.com/) - eine nichtrelationelle Datenbank, dazu dann [Mongoose](http://mongoosejs.com/) als Modul zur Verknüpfung von Backend und Datenbank
* [Handlebars.js](https://handlebarsjs.com/) - eine Template-Rendering-Engine fürs Frontend

Die UI ist auf Basis eines [Dashboard-Templates](https://github.com/pinussilvestrus/fpv-logfile-analyzer/tree/master/public/light-bootstrap-dashboard) erstellt wurden.
