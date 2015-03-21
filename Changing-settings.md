All settings are located in the **system folder**. You can adjust your website here.

![Screenshot](images/system-screenshot.png)

The `config` folder contains configuration files. The `core` folder and `plugins` folder are for the Yellow software itself. The `snippets` folder and `templates` folder define the functionality of your website. The `themes` folder stores the visual design of your website.

Changes in these folders affect the entire website.

Configuration
-------------
The main configuration file is `system/config/config.ini`. Here's an example:

    sitename = Anna Svensson Design
    author = Anna Svensson
    language = en
    theme = default
    template = default

You can define the default settings of your website here. For a new installation you should set `sitename`, `author` and `language`. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download. 

The visual design of your website is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/). 

When something goes wrong your website will show an error page with a [status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes). The file `system/config/error404.txt` defines how a missing file looks like.

Extensions
----------
The installation of Yellow doesn't come with a lot of features. You get the most important things to build your website and can add more features yourself. For example a blog, a wiki or a search. There are [templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) you can download.

[Next: Tutorials →](Home)