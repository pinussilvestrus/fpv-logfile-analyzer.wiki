Für die Installation der Node.js Web-Anwendung auf `localhost:3100` steht bereits eine detaillierte Anwendung innerhalb der [Readme-Datei](https://github.com/pinussilvestrus/fpv-logfile-analyzer/blob/master/README.md) dieses Projekt bereit. Bei Schwierigkeiten bitte an [pinussilvestrus](https://github.com/pinussilvestrus) wenden. 

Die Anwendung kann folgendermaßen bedient werden:

- Start über Browser unter `http://localhost:3100` (oder die URL, auf der es in Production deployed wurde)

![image](https://user-images.githubusercontent.com/9433996/43490318-77163908-9520-11e8-8c68-477ea8f2fd95.png)

- Falls vorher `npm run setup` korrekt ausgeführt wurde, existiert bereits ein Standarduser (Benutzername: niklaskiefer, Passwort: IalKBJBKxG7$). Ansonsten muss ein User in der Datenbank angelegt werden! Anmeldedaten für Login benutzen.

![image](https://user-images.githubusercontent.com/9433996/43490388-b6d0538a-9520-11e8-8ab4-88cb52ff61bc.png)

- Auf dem Dashboard können die Berechnungs-Parameter verwaltet werden. Die gegenwärtige Berechnungsgrundlage findet sich [hier](https://docs.google.com/document/d/1SF0vrBLKHBzJuAh-gRYZQlBSp0ckI7uhUETIqqISL3M/edit#), der Zugriff kann auf Anfrage erhoben werden. Sie kann aber auch im [Calculations-Helper](https://github.com/pinussilvestrus/fpv-logfile-analyzer/blob/master/lib/calculationHelper.js) angepasst werden.

![image](https://user-images.githubusercontent.com/9433996/43490421-d5068540-9520-11e8-8630-cc44c0fbd679.png)

- Unter "Messungen" erhält man eine Übersicht aller derzeit gespeicherten Messungen. 

![image](https://user-images.githubusercontent.com/9433996/43490499-3185d794-9521-11e8-9940-f09e21f550bc.png)

- Mittels Klick auf eine Messungen kann auf detaillierte Informationen zugegriffen werden.

![image](https://user-images.githubusercontent.com/9433996/43490556-7213a6e2-9521-11e8-9bb9-f7e66f5d68f1.png)

- Unter "Neue Messung" kann eine neue Messung erstellt werden. Dafür steht ein HTML-Formular bereit. Für "Messdatei" muss eine fhem-Logdatei ausgewählt werden. Optional kann ein Time-Offset hinzugefügt werden, damit im Diagramm unter der Detailseite der später erstellten Messung der richtige Zeitraum angezeigt wird, falls das Messgerät ein fehlerhaftes Datum angezeigt wird. Die Offsets können  

![image](https://user-images.githubusercontent.com/9433996/43490566-85138758-9521-11e8-9109-710b0c9bffc9.png)
