All system files are located in the **system folder**. You can change your settings here.

![Screenshot](images/system-screenshot.png)

The `config` folder contains configuration files. The `core` folder is for the Yellow software itself. The `plugins` folder is for additional Yellow features. The `snippets` folder and `templates` folder define the functionality of your website. The `themes` folder stores the visual design of your website.

Changes in these folders affect the entire website.

Configuration
-------------
The main configuration file is `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. Here's an example:

    sitename = Anna Svensson Design
    author = Anna Svensson
    theme = default
    template = default
    language = en

These settings can be overwritten in the individual settings of a page. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

Themes
------
The visual design of pages is defined with themes. There's a default theme defined in file `system/config/config.ini`. A different theme can be defined in the settings of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, the name of the current folder or the default theme is used. 

Start with a theme that you like. There are [themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes) you can download.

Templates and snippets
----------------------
The functionality of pages is defined with templates. Templates are often made from smaller building blocks called snippets. There's a default template defined in file `system/config/config.ini`. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/templates/blog.php`. Otherwise, the name of the current folder or the default template is used. 

Create your own templates. There are [templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) and [snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) you can download.

Error handling
--------------
Yellow will tell you when something goes wrong. A missing file shows "File not found" with corresponding [HTTP status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes). The file `system/config/error404.txt` defines how a missing file looks like. Check the web server logfile for further information.

[Next: Tutorials →](Home)