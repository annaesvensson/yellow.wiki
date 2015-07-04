All settings are located in the **system folder**. You can adjust your website here.

![Screenshot](images/system-screenshot.png)

The `config` folder contains configuration files. The `core` folder is for the Yellow software itself. The plugins `folder` is for additional features. The `themes` folder is for the visual design of your website. Changes in these folders affect the entire website.

Configuration
-------------
The main configuration file is `system/config/config.ini`. Here's an example:

    sitename = Anna Svensson Design
    author = Anna Svensson
    language = en
    theme = flatsite

You can define the default settings of your website here. For a new installation you should set `sitename`, `author` and `language`. There are [languages](https://github.com/datenstrom/yellow-extensions/tree/master/languages) you can download. 

When something goes wrong your website will show an error page with a [status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes). The file `system/config/page-error-404.txt` defines how a missing file looks like.

Extensions
----------
The installation of Yellow doesn't come with a lot of features. You get the most important things to build a website and can add more. For example a contact page or search. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins) and [themes](http://demo.datenstrom.se/themes/) you can download.

[Next: How to make a website →](How-to-make-a-website)