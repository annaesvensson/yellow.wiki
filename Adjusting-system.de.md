System angleichen
=================
Alle Systemdateien befinden sich im **System-Verzeichnis**. Hier änderst du Einstellungen.

![Screenshot](images/system-screenshot.png)

Das `config`-Verzeichnis enthält Konfigurationsdateien. Das `core`-Verzeichnis ist für die Yellow-Software. Das `plugin`-Verzeichnis ist für Yellow-Erweiterungen. Die meisten Einstellungen geschehen in den `snippets` und `templates`-Verzeichnissen, dort wird die Funktionalität der Webseite definiert. Im `themes`-Verzeichnis speichert man das visuelle Design einer Webseite.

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
Das visuelle Design von Seiten legt man mit Themes fest. Es gibt ein Standart-Theme in der Datei `system/config/config.ini`. Ein unterschiedliches Theme kann man in den Einstellungen einer Seite festlegen, z.B. `Theme: popular` benutzt die Datei `system/themes/popular.css`. Ansonsten wird das Standart-Theme oder das mit dem Verzeichnisnamen benutzt.

Fange mit einem Theme an das du magst. Es gibt [Themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes) die man herunterladen kann.

Templates
---------
Die Ausgabe von Seiten wird durch Templates gesteuert. Es gibt ein Standart-Template in der Datei `system/config/config.ini`. Ein unterschiedliches Template kann man in den Einstellungen einer Seite festlegen, z.B. `Template: blog` benutzt die Datei `system/templates/blog.php`. Ansonsten wird das Standart-Template oder das mit dem Verzeichnisnamen benutzt.


Das Standart-Template einer Webseite ist die Datei `system/templates/default.php`:

    <?php /* Default template */ ?>
    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("sitename") ?>
    <?php $yellow->snippet("navigation") ?>
    <?php $yellow->snippet("content") ?>
    <?php $yellow->snippet("footer") ?>

Schreibe Templates mit der [Yellow-API](Yellow-API). Es gibt [Templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) die man herunterladen kann.

Snippets
--------
Snippets sind Codeschnipsel. Sie erlauben es den selben Code in mehreren Templates wiederzuverwenden:

    <?php $yellow->snippet("navigation") ?>

Du kannst Argumente an Snippets weitergeben:

    <?php $yellow->snippet("example", $argument1, $argument2) ?>

Schau dir die vorhandenen Snippets an. Es gibt [Snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) die man herunterladen kann.

Fehlerbehandlung
----------------
Yellow meldet wenn etwas falsch läuft. Eine fehlende Datei zeigt "File not found" an mit entsprechenden [HTTP-Statuscode](http://de.wikipedia.org/wiki/HTTP-Statuscode). Die Datei `system/config/error404.txt` legt fest wie eine fehlende Datei aussieht. Siehe Webserver-Log für weitere Informationen.

[Weiter: Anleitungen →](Home.de)