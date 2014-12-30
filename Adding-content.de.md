Inhalt hinzufügen
=================
Alle Inhalte befinden sich im **Content-Verzeichnis**. Hier aktualisiere du deine Webseite. 

![Screenshot](images/content-screenshot.png)

Die Installation von Yellow hat zwei Content-Verzeichnisse. Es ist nur ein Beispiel um loszulegen, verändere es so wie du willst. Alle Content-Verzeichnisse stehen auf deiner Webseite zur Verfügung. In jedem Verzeichnis gibt es eine Datei mit Namen `page.txt` oder dem Namen des Verzeichnisses. Man kann auch weitere Textdateien hinzufügen.

Im Prinzip ist das was du im Dateimanager siehst die Webseite die du bekommst.

Dateien und Verzeichnisse
-------------------------
Die Navigation wird automatisch aus deinen Content-Verzeichnissen erstellt. Es werden nur Verzeichnisse mit einem Präfix in der Navigation angezeigt. Verzeichnisse mit Präfix sind für sichtbare Seiten, Verzeichnisse ohne Präfix sind für unsichtbare Seiten. Der Unterschied ist dass unsichtbare Seiten nicht in Navigation, Suche und so weiter auftauchen. Alle Dateien und Verzeichnisse können einen Präfix zum Sortieren benutzen:

1. Verzeichnisse können einen numerischen Präfix haben, z.B. `1-home` `2-about`
2. Dateien können einen Datumspräfix haben, z.B. `2013-04-07-blog-article.txt`
3. Ohne Präfix bedeutet es gibt keine besondere Reihenfolge, z.B. `wiki-article.txt`

Präfix und Suffix werden aus der Adresse entfernt, damit es besser aussieht. Zum Beispiel ist das Verzeichnis `content/2-about/` vorhanden als `http://website/about/`. Die Datei `content/2-about/contact.txt` wird zu `http://website/about/contact`.

Textdateien
-----------
Lass uns einen Blick auf Textdateien werfen. Öffne die Datei `content/1-home/page.txt` in deinem Lieblingseditor. Es werden Einstellungen und Text der Seite angezeigt. Ganz oben kannst du `Title` und weitere [Einstellungen](https://github.com/markseu/yellowcms/wiki/Yellow-API#meta-data) ändern:

    ---
    Title: Home
    ---
    Your website works!
    
    You can now edit this page or use your text editor.

Es ist möglich mehrere Sprachen und internationale Zeichen zu verwenden.

Textformatierung
----------------
Du kannst Seiten mit [Markdown](http://de.wikipedia.org/wiki/Markdown) schreiben. Schreibe Text größtenteils wie eine E-Mail und es wird zur Webseite. Erweitertes Formatieren ist mit [HTML](http://de.wikipedia.org/wiki/HTML) und [Plugins](https://github.com/markseu/yellowcms-extensions/tree/master/plugins) möglich.

Text hervorheben:

    Normal *Kursiv* **Fettschrift** `Code`

Eine Liste erstellen:

    * Punkt eins
    * Punkt zwei
    * Punkt drei

Einen Link erstellen:

    http://datenstrom.se/yellow
    [Yellow](http://datenstrom.se/yellow)
    [About](/about/)

[Weiter: Medien hinzufügen →](Adding-media.de)