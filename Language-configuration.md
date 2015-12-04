Here's how to set up a website with multiple languages.

## Individual pages

The first option is to translate individual pages. There's a default language defined in file `system/config/config.ini`. A different language can be defined in the settings of a page, for example `Language: en` defines English. Here's an example:

```
---
Title: About us
Language: en
---
Birds of a feather flock together.
```

Let's translate this page into German:

```
---
Title: Über uns
Language: de
---
Wo zusammenwächst was zusammen gehört.
```

Now translate this page into French:

```
---
Title: À propos de nous
Language: fr
---
Oiseaux du même plumage volent ensemble.
```

You need to download [languages](https://github.com/datenstrom/yellow-extensions/tree/master/languages) for each language used on your website.

## Multi language mode

The second option is to enable multi language mode and translate the whole website. Open file `system/config/config.ini` and change `MultiLanguageMode: 1`. Create a new folder `1-en` in your `content` folder, put all your previous content inside this folder.

![Screenshot](images/multi-language.png)

The screenshot shows the folders `1-en`, `2-de` and `3-fr`.  It gives you the following URLs `http://website/` `http://website/de/` `http://website/fr/` for English, German and French. Here's another configuration:

![Screenshot](images/multi-language-default.png)

The screenshot shows the folders `1-en`, `2-de`, `3-fr` and `default`. It gives you the following URLs  `http://website/en/` `http://website/de/` `http://website/fr/`, plus a default page `http://website/` that automatically detects the visitor's language. 

You need to download [languages](https://github.com/datenstrom/yellow-extensions/tree/master/languages) for each language used on your website. After setting up languages, have a look at your website. You can use a [custom navigation](Yellow-customisation#custom-navigation) to show a language selection, open file `system/config/config.ini` and change `Navigation: navigation-multilanguage`. 

## Language features
* **Multiple languages**: You can can create pages in different languages
* **Multiple users**: You can create user accounts in different languages
* **Landing page**: You can automatically detect the visitor's language
* **Search friendly**: Your website supports search engines and clean-URLs
* **No database**: Everything is just files and folders.

[Next: Security configuration →](Security-configuration)