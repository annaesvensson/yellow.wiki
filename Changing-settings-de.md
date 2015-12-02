Einstellungen ändern
====================
Alle Einstellungen befinden sich im `system`-Verzeichnis. Hier machst du Anpassungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `plugins`-Verzeichnis enthält die Yellow-Software. Das `themes`-Verzeichnis ist für das Aussehen der Webseite zuständig. Änderungen in diesen Verzeichnissen wirkt sich auf die gesamte Webseite aus.

Einstellungen
-------------
Die zentrale Konfigurationsdatei ist `system/config/config.ini`. Hier ist ein Beispiel:

    Sitename: Anna Svensson Design
    Author: Anna Svensson
    Language: de
    Theme: flatsite

Dort kann man die Standardeinstellungen festlegen. Bei einer neuen Installation sollte man `Sitename`, `Author` und `Language` anpassen. Es ist möglich unterschiedliche [Einstellungen](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) ganz oben auf jeder Seite festzulegen. Es gibt [Sprachen](https://github.com/datenstrom/yellow-extensions/tree/master/languages) zum Herunterladen.

Falls Probleme auftreten wird eine Fehlerseite angezeigt. Wenn der Webbrowser eine Datei anfragt die der Webserver nicht finden kann wird "File not found" angezeigt. Die Datei `system/config/page-error-404.txt` legt fest wie eine fehlende Datei aussieht.

Erweiterungen
-------------
Die Installation von Yellow kommt nicht mit einer Menge an Funktionen. Man bekommt die wichtigsten Sachen um eine Webseite zu erstellen und kann mehr hinzufügen. Zum Beispiel eine Kontaktseite oder Suche. Es gibt [Plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins) und [Themes](http://demo.datenstrom.se/themes/) zum Herunterladen.

[Weiter: Webseiten erstellen →](How-to-make-a-website)