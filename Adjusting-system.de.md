System angleichen
=================
Alle Systemdateien befinden sich im **System-Verzeichnis**. Hier änderst du Einstellungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `core`-Verzeichnis ist für die Yellow-Software. Das `plugin`-Verzeichnis ist für Yellow-Erweiterungen. Das `snippets`-Verzeichnis und `templates`-Verzeichnis bestimmen die Funktionalität einer Webseite. Im `themes`-Verzeichnis speichert man das visuelle Design einer Webseite.

Änderungen in diesen Verzeichnissen wirken sich auf alle Webseiten aus.

Einstellungen
-------------
Die zentrale Konfigurationsdateie ist `system/config/config.ini`. Dort kannst du die Standardeinstellungen deiner Webseite festlegen. Bei einer neuen Installation sollte man Sitename, Author und Sprache einstellen:

    sitename = Anna Svensson Design
    author = Anna Svensson
    theme = default
    template = default
    language = de

Diese Einstellungen kann man in den individuellen Einstellungen einer Seite überschreiben. Es gibt [Sprachen](https://github.com/markseu/yellowcms-extensions/tree/master/languages) die man herunterladen kann.

Themes
------
Das visuelle Design von Seiten legt man mit Themes fest. Es gibt ein Standart-Theme in der Datei `system/config/config.ini`. Ein unterschiedliches Theme kann man in den Einstellungen einer Seite festlegen, z.B. `Theme: flatsite` benutzt die Datei `system/themes/flatsite.css`. Ansonsten wird der aktuelle Verzeichnisname oder das Standart-Theme benutzt.

Fange mit einem Theme an das du magst. Es gibt [Themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes) die man herunterladen kann.

Templates und Snippets
----------------------
Die Funktionalität von Seiten wird durch Templates gesteuert. Templates werden häufig aus kleineren Bausteinen erstellt, die man Snippets nennt. Es gibt ein Standart-Template in der Datei `system/config/config.ini`. Ein unterschiedliches Template kann man in den Einstellungen einer Seite festlegen, z.B. `Template: blog` benutzt die Datei `system/templates/blog.php`. Ansonsten wird der aktuelle Verzeichnisname oder das Standart-Template benutzt.

Erstelle eigene Templates. Es gibt [Templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) und [Snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) die man herunterladen kann.

Fehlerbehandlung
----------------
Yellow meldet wenn etwas falsch läuft. Eine fehlende Datei zeigt "File not found" an mit entsprechenden [HTTP-Statuscode](http://de.wikipedia.org/wiki/HTTP-Statuscode). Die Datei `system/config/error404.txt` legt fest wie eine fehlende Datei aussieht. Siehe Webserver-Log für weitere Informationen.

[Weiter: Anleitungen →](Home.de)