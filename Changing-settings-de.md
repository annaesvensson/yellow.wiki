Einstellungen ändern
====================
Alle Einstellungen befinden sich im **System-Verzeichnis**. Hier machst du Anpassungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `core`-Verzeichnis ist für die Yellow-Software. Das `plugin`-Verzeichnis ist für zusätzliche Funktionen. Das `themes`-Verzeichnis ist für das Aussehen deiner Webseite zuständig. Änderungen in diesen Verzeichnissen wirkt sich auf die gesamte Webseite aus.

Einstellungen
-------------
Die zentrale Konfigurationsdatei ist `system/config/config.ini`. Hier ist ein Beispiel:

    sitename = Anna Svensson Design
    author = Anna Svensson
    language = de
    theme = flatsite

Dort kann man Standardeinstellungen festlegen. Bei einer neuen Installation sollte man `sitename`, `author` und `language` anpassen. Es gibt [Sprachen](https://github.com/datenstrom/yellow-extensions/tree/master/languages) zum Herunterladen.

Falls Probleme auftreten wird eine Fehlerseite mit einem [Statuscode](http://de.wikipedia.org/wiki/HTTP-Statuscode) angezeigt. Die Datei `system/config/page-error-404.txt` legt fest wie eine fehlende Datei aussieht.

Erweiterungen
-------------
Die Installation von Yellow kommt nicht mit einer Menge an Funktionen. Man bekommt die wichtigsten Sachen um eine Webseite zu erstellen und kann mehr hinzufügen. Zum Beispiel eine Kontaktseite oder Suche. Es gibt [Plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins) und [Themes](http://demo.datenstrom.se/themes/) zum Herunterladen.

[Weiter: Webseiten erstellen →](How-to-make-a-website)