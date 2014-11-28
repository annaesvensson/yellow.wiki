Here's how to set up a website with multiple languages.

## Individual pages

The first option is the easiest, you translate individual pages. This works well when you need only a few pages in a different language. There's a default language defined in file `system/config/config.ini`. A different language can be defined in the settings of a page, for example `Language: en` defines English language. Here's an example:

~~~~
---
Title: About us
Language: en
---
Birds of a feather flock together.
~~~~

Let's translate it to German:

~~~~
---
Title: Über uns
Language: de
---
Wo zusammenwächst was zusammen gehört.
~~~~

Now translate it to French:

~~~~
---
Title: À propos de nous
Language: fr
---
Oiseaux du même plumage volent ensemble.
~~~~

## Whole website

The second option is to enable multi language mode and translate the whole website. Open file `system/config/config.ini` and change `multiLanguageMode = 1`. Create a new folder `1-en` in your content directory,  put all your previous content inside this folder. This is now the default language for your website. If your default language is not English, please name the folder correspondingly.

![screen shot 2014-10-07 at 01 29 21](https://cloud.githubusercontent.com/assets/2429165/4535292/de942ec0-4db0-11e4-9c72-8b45dc3ee5be.png)

The screenshot shows the folders `1-en`, `2-de` and `3-fr` for English, German and French.  It gives you the following URLs `http://website/` `http://website/de/` `http://website/fr/`. Here's another configuration:

![screen shot 2014-10-07 at 22 23 12](https://cloud.githubusercontent.com/assets/2429165/4549664/fabe5e18-4e5f-11e4-9fe3-9cf4703216d5.png)

This screenshot shows the folders `1-en`, `2-de`, `3-fr` and `default`. It gives you URLs with language prefix `http://website/en/` `http://website/de/` `http://website/fr/` and a landing page that detects the visitor's language.

As a final step translate text lines in system/config folder. There should be one file per language. File names should use the following convention:

    system/config/language-en.ini
    system/config/language-de.ini
    system/config/language-fr.ini

There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

## Multi language features
* **default language**: You can select one default language for all pages
* **language prefix**: Your URLs can have an optional language prefix 
* **landing page**: You can automatically detect visitor's language
* **admin friendly**: Your templates and snippets work unchanged
* **SEO friendly**: Your website is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features
* [How to add a language selection to website](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/languagesite)
* [How to show different languages for a page](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/language)
* [How to restrict which users can edit a page](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/userpermissions)
