All settings are located in the **system folder**. You can adjust your website here.

![Screenshot](images/system-screenshot.png)

The `config` folder contains configuration files. The `core` folder is for the Yellow software itself. The `plugins` folder is for additional Yellow features. The `snippets` folder and `templates` folder define the functionality of your website. The `themes` folder stores the visual design of your website.

Changes in these folders affect the entire website.

Configuration
-------------
The main configuration file is `system/config/config.ini`. Here's an example:

    sitename = Anna Svensson Design
    author = Anna Svensson
    theme = default
    template = default
    language = en

You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download. 

The visual design of your website is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/). 

Errors
------
Yellow will tell you when something goes wrong. A missing file shows "File not found" with corresponding [status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes). The file `system/config/error404.txt` defines how a missing file looks like.

[Next: Tutorials →](Home)