Einstellungen ändern
====================
Alle Einstellungen befinden sich im **System-Verzeichnis**. Hier machst du Anpassungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `core`-Verzeichnis ist für die Yellow-Software. Das `plugin`-Verzeichnis ist für Yellow-Erweiterungen. Das `snippets`-Verzeichnis und `templates`-Verzeichnis bestimmen die Funktionalität einer Webseite. Im `themes`-Verzeichnis speichert man das visuelle Design einer Webseite.

Änderungen in diesen Verzeichnissen wirkt sich auf die gesamte Webseite aus.

Einstellungen
-------------
Die zentrale Konfigurationsdatei ist `system/config/config.ini`. Dort kannst du die Standardeinstellungen deiner Webseite festlegen. Bei einer neuen Installation sollte man Sitename, Author und Sprache einstellen:

    sitename = Anna Svensson Design
    author = Anna Svensson
    theme = default
    template = default
    language = de

Diese Einstellungen kann man in den individuellen Einstellungen einer Seite überschreiben. Es gibt [Sprachen](https://github.com/markseu/yellowcms-extensions/tree/master/languages) die man herunterladen kann.

Themes
------
Das visuelle Design von Seiten legt man mit Themes fest. Es gibt ein Standart-Theme für alle Seiten. Ein unterschiedliches Theme kann man in den Einstellungen einer Seite festlegen, z.B. `Theme: flatsite` benutzt die Datei `system/themes/flatsite.css`. Ansonsten wird der aktuelle Verzeichnisname oder das Standart-Theme benutzt.

Fange mit einem Theme an das du magst. Es gibt [Themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes) die man herunterladen kann.

Erstelle eigene Templates. Es gibt [Templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) und [Snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) die man herunterladen kann.

Fehlerbehandlung
----------------
Yellow meldet wenn etwas falsch läuft. Eine fehlende Datei zeigt "File not found" an mit entsprechenden [HTTP-Statuscode](http://de.wikipedia.org/wiki/HTTP-Statuscode). Die Datei `system/config/error404.txt` legt fest wie eine fehlende Datei aussieht. Siehe Webserver-Log für weitere Informationen.

[Weiter: Anleitungen →](Home.de)