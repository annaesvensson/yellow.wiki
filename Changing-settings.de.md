Einstellungen ändern
====================
Alle Einstellungen befinden sich im **System-Verzeichnis**. Hier machst du Anpassungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `core`-Verzeichnis ist für die Yellow-Software. Das `plugin`-Verzeichnis ist für Yellow-Erweiterungen. Das `snippets`-Verzeichnis und `templates`-Verzeichnis bestimmen die Funktionalität einer Webseite. Im `themes`-Verzeichnis speichert man das visuelle Design einer Webseite.

Änderungen in diesen Verzeichnissen wirkt sich auf die gesamte Webseite aus.

Einstellungen
-------------
Die zentrale Konfigurationsdatei ist `system/config/config.ini`. Hier ist ein Beispiel:

    sitename = Anna Svensson Design
    author = Anna Svensson
    theme = default
    template = default
    language = de

Dort kannst du die Standardeinstellungen deiner Webseite festlegen. Bei einer neuen Installation sollte man Sitename, Author und Sprache einstellen. Es gibt [Sprachen](https://github.com/markseu/yellowcms-extensions/tree/master/languages) die du herunterladen kannst.

Das visuelle Design von Seiten legt man mit Themes fest. Du kannst das Standart-Theme verändern oder eines der [Yellow-Themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes) herunterladen.

Fehler
------
Yellow meldet wenn etwas falsch läuft. Eine fehlende Datei zeigt "File not found" an mit entsprechenden [Statuscode](http://de.wikipedia.org/wiki/HTTP-Statuscode). Die Datei `system/config/error404.txt` legt fest wie eine fehlende Datei aussieht.

[Weiter: Anleitungen →](Home.de)