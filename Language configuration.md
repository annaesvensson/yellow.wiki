Here's how to set up a website with multiple languages.

## Individual pages

The first option is the easiest, translate individual pages only. This works well when you need just a few pages in a different language. There's a default language defined in file `system/config/config.ini`. A different language can be defined in the settings of a page, for example `Language: en` defines English language. Here's an example:

```
---
Title: About us
Language: en
---
Birds of a feather flock together.
```

Let's translate it to German:

```
---
Title: Über uns
Language: de
---
Wo zusammenwächst was zusammen gehört.
```

Now translate it to French:

```
---
Title: À propos de nous
Language: fr
---
Oiseaux du même plumage volent ensemble.
```

There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

## Whole website

The second option is to enable multi language mode and translate the whole website. Open file `system/config/config.ini` and change `multiLanguageMode = 1`. Create a new folder `1-en` in your content directory,  put all your previous content inside this folder. This is now the default language for your website. If your default language is not English, please name the folder correspondingly.

![Screenshot](images/multi-language.png)

The screenshot shows the folders `1-en`, `2-de` and `3-fr`.  It gives you the following URLs `http://website/` `http://website/de/` `http://website/fr/` for English, German and French. Here's another configuration:

![Screenshot](images/multi-language-default.png)

The screenshot shows the folders `1-en`, `2-de`, `3-fr` and `default`. It gives you URLs with language prefix `http://website/en/` `http://website/de/` `http://website/fr/`, plus a landing page that detects the visitor's language.

As a final step translate language files. There should be one language file per language. The default language file is `system/config/language-en.ini`. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

## Language features
* **Default language**: You can select a default language for all pages
* **Language prefix**: You can have a language prefix in URLs
* **Landing page**: You can automatically detect visitor's language
* **Admin friendly**: Your templates and snippets work unchanged
* **SEO friendly**: Your website is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features
* [How to add a language selection to website](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/languagesite)
* [How to show multiple languages on a page](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/language)
* [How to restrict which users can edit a page](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/userpermissions)
