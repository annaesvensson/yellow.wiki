Modifier les paramètres
=======================
Tout les paramètres de votre site web se trouvent dans le **dossier system**. Vous pouvez ajuster différents paramètres selon votre besoin.

![Screenshot](https://raw.githubusercontent.com/wiki/datenstrom/yellow/images/system-screenshot.png)

Le dossier `config` contient les fichiers de configurations. Le dossier `core` contient l'application Yellow elle-même. Le dossier `plugins` permet d'ajouter des fonctionnalités supplémentaires. Le dossier `themes` concerne l'aspect visuel de votre site web. Apporter des changements dans ces dossiers affectera entièrement votre site web.

Configuration
-------------
Le fichier de configuration principal est `system/config/config.ini`. Voici un exemple:

    sitename = Anna Svensson Design
    author = Anna Svensson
    language = fr
    theme = flatsite

Vous pouvez y définir les paramètres par défaut pour votre site web. Lors d'une nouvelle installation, il est conseillé de changer le titre de votre site `sitename`, l'auteur `author`, et la langue `language`. Sur ce point, vous devrez [télécharger la langue](https://github.com/datenstrom/yellow-extensions/tree/master/languages) correspondante.

Quand quelque chose ne marche pas, votre site web vous indiquera l'erreur sous la forme d'un [code HTTP](https://fr.wikipedia.org/wiki/Liste_des_codes_HTTP). Le fichier `system/config/page-error-404.txt` définit l'aperçu d'une page introuvable.

Extensions
----------
Yellow s'installe avec un minimum de fonctionnalité. Vous avez de quoi créer un site web et quelques pages, mais vous souhaitez peut-être intégrer un formulaire de contact ou un moteur de recherche ? Il existe une liste de [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins) et de [thèmes](http://demo.datenstrom.se/themes/) spécifiques à télécharger.

[Suivant: Comment faire un site web →](How-to-make-a-website)