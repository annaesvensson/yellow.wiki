Modifier les paramètres
=======================
Tout les paramètres de votre site web se trouvent dans le dossier `system`. Vous pouvez ajuster différents paramètres selon votre besoin.

![Screenshot](https://raw.githubusercontent.com/wiki/datenstrom/yellow/images/system-screenshot.png)

Le dossier `config` contient les fichiers de configurations. Le dossier `plugins` contient l'application Yellow. Le dossier `themes` concerne l'aspect visuel de votre site web. Apporter des changements dans ces dossiers affectera entièrement votre site web.

Configuration
-------------
Le fichier de configuration principal est `system/config/config.ini`. Voici un exemple:

    Sitename: Anna Svensson Design
    Author: Anna Svensson
    Language: fr
    Theme: flatsite

Vous pouvez y définir les paramètres par défaut pour votre site web. Lors d'une nouvelle installation, il est conseillé de changer le titre de votre site `Sitename`, l'auteur `Author`, et la langue `Language`. Tous les [paramètres](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) peuvent être ajustés individuellement au haut de la page. Sur ce point, vous devrez [télécharger la langue](https://github.com/datenstrom/yellow-extensions/tree/master/languages) correspondante.

Quand quelque chose ne marche pas, votre site web vous indiquera l'erreur. Quand un navigateur web demande un fichier que le serveur web ne peut pas trouver, votre site web affichera "File not found". Le fichier `system/config/page-error-404.txt` définit l'aperçu d'une page introuvable.

Extensions
----------
Yellow s'installe avec un minimum de fonctionnalité. Vous avez de quoi créer un site web et quelques pages, mais vous souhaitez peut-être intégrer un formulaire de contact ou un moteur de recherche ? Il existe une liste de [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins) et de [thèmes](http://demo.datenstrom.se/themes/) spécifiques à télécharger.

[Suivant: Comment faire un site web →](How-to-make-a-website)