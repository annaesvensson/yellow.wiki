Einstellungen ändern
====================
Alle Einstellungen befinden sich im **System-Verzeichnis**. Hier machst du Anpassungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `core`-Verzeichnis und das `plugin`-Verzeichnis sind für die Yellow-Software. Das `snippets`-Verzeichnis und `templates`-Verzeichnis bestimmen die Funktionalität einer Webseite. Im `themes`-Verzeichnis speichert man das visuelle Design einer Webseite.

Änderungen in diesen Verzeichnissen wirkt sich auf die gesamte Webseite aus.

Einstellungen
-------------
Die zentrale Konfigurationsdatei ist `system/config/config.ini`. Hier ist ein Beispiel:

    sitename = Anna Svensson Design
    author = Anna Svensson
    theme = default
    template = default
    language = de

Dort kannst du die Standardeinstellungen festlegen. Bei einer neuen Installation sollte man Sitename, Author und Sprache einstellen. Es gibt [Sprachen](https://github.com/markseu/yellowcms-extensions/tree/master/languages) zum Herunterladen.

Das visuelle Design von Seiten legt man mit Themes fest. Du kannst das Standart-Theme verändern oder eines der [Yellow-Themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes) herunterladen.

Falls Probleme auftreten wird eine Fehlerseite mit einem [Statuscode](http://de.wikipedia.org/wiki/HTTP-Statuscode) angezeigt. Die Datei `system/config/error404.txt` legt fest wie eine fehlende Datei aussieht.

Erweiterungen
-------------
Die Installation von Yellow kommt nicht mit vielen Funktionen. Es ist nur das Wichtigste dabei das man braucht und man kann selbst neue Funktionen hinzufügen. Zum Beispiel ein Blog, ein Wiki oder eine Suche. Es gibt [Templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) zum Herunterladen.

[Weiter: Anleitungen →](Home.de)