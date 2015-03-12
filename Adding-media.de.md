Medien hinzufügen
=================
Alle Medien befinden sich im **Media-Verzeichnis**. Hier speicherst du Bilder und Dateien.

![Screenshot](images/media-screenshot.png)

Das `downloads`-Verzeichnis enthält Dateien zum Herunterladen. Das `images`-Verzeichnis ist zum Speichern deiner Bilder. Bei einer kleinen Webseite kannst du alle Bilder in ein Verzeichnis ablegen, ansonsten benutzt man mehrere Verzeichnisse. Alle `media`-Verzeichnisse und Dateitypen stehen auf deiner Webseite zur Verfügung.

Erstelle weitere Verzeichnisse und organisiere Medien so wie du willst.

Bilder
------
Hier ist beschreiben wie man Bilder auf einer Seite verwendet. Öffne die Datei `content/1-home/page.txt` in deinem Lieblingseditor. Füge `![image](icon.png)` zum Text der Seite hinzu. Die Startseite zeigt jetzt das Icon deiner Webseite an. 

`![image](icon.png)` zeigt das Bild `http://website/images/icon.png`  
`![image](picture.jpg)` zeigt das Bild `http://website/images/picture.jpg`  

Um weitere Bilder zu verwenden, lege weiter Dateien in dein Bilder-Verzeichnis.

Bildgrößen ändern
-----------------
Yellow hat keine eingebaute Bildbearbeitung, aber es gibt das [Image Plugin](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/image) um Bildgrößen zu ändern und Thumbnails zu erzeugen.

`[image icon.png]` zeigt das Bild `http://website/images/icon.png`  
`[image picture.jpg]` zeigt das Bild `http://website/images/picture.jpg`  

Unterschiedliche Stille:

    [image picture.jpg Picture left]
    [image picture.jpg Picture right]

Unterschiedliche Größen:

    [image picture.jpg Picture - 320 200]
    [image picture.jpg Picture - 50%]

Du kannst Bilder in beliebiger Größe verwenden.

Videos
------
Yellow hat keine eingebaute Videounterstützung, aber du kannst das [Youtube](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/youtube) und [Vimeo Plugin](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/vimeo) benutzen um Videos einzubinden.

`[youtube fhs55HEl-Gc]` zeigt `http://www.youtube.com/watch?v=fhs55HEl-Gc`  
`[vimeo 13387502]` zeigt `http://vimeo.com/13387502`  

Ein Youtube-Video einbinden:

    [youtube fhs55HEl-Gc]
    [youtube fhs55HEl-Gc right 200 112]

Ein Vimeo-Video einbinden:

    [vimeo 13387502]
    [vimeo 13387502 right 200 112]

[Weiter: Einstellungen ändern →](Changing-settings.de)