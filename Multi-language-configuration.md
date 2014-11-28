Here's how to set up a website with multiple languages.

## Individual pages

The first option is the easiest, you translate individual pages. This works well when you need only a few pages in a different language. There's a default language defined in the main configuration `system/config/config.ini`. A different language can be defined in the settings of a page, for example `Language: en` selects English language. Here's an example:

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

Finally translate it to French:

~~~~
---
Title: À propos de nous
Language: fr
---
Oiseaux du même plumage volent ensemble.
~~~~

## Whole website

The second option is to enable multi language mode and translate the whole website. 

To enable multi language mode open `system/config/config.ini` and change `multiLanguageMode = 1`. Create a new folder `1-en` in your content directory,  put all your previous content inside this folder. This is now the default language for your website. If your default language is not English, please name the folder correspondingly.

![screen shot 2014-10-07 at 01 29 21](https://cloud.githubusercontent.com/assets/2429165/4535292/de942ec0-4db0-11e4-9c72-8b45dc3ee5be.png)

The screenshot shows the folders `1-en`, `2-de` and `3-fr` for English, German and French.  It gives you URLs with language prefix, e.g. `http://website/` `http://website/de/` `http://website/fr/`. You can add as many languages as you like.

If you want a landing page, add a `default` folder as well. 

![screen shot 2014-10-07 at 22 23 12](https://cloud.githubusercontent.com/assets/2429165/4549664/fabe5e18-4e5f-11e4-9fe3-9cf4703216d5.png)

The landing page can redirect to the correct language. It gives you URLs with language prefix, e.g. `http://website/en/` `http://website/de/` `http://website/fr/`. There are [snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) to show all available languages.

As a final step translate text lines in system/config folder. There should be one file per language. Filenames should use the following convention:

    system/config/language-en.ini
    system/config/language-de.ini
    system/config/language-fr.ini

Note: There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.