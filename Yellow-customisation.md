Yellow adjusts to you.

Plugins
-------
Plugins add more features to your website. The installation of Yellow doesn't come with a lot of features. You get the most important things and can add more yourself. For example a blog, a wiki or a search. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/) you can download. 

Themes
------
The visual design of your website is defined with themes. There's a default theme for all pages. A different theme can be defined in the settings at the top of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, Yellow checks if there's a theme with the name of the current folder.

Start with a theme that you like. There are [themes](http://demo.datenstrom.se/themes/) you can download.

Templates and snippets
----------------------
The functionality of your website is defined with templates. Templates are created with smaller blocks called snippets. There's a default template for all pages. A different template can be defined in the settings of a page, for example `Template: default` uses the file `system/themes/templates/default.html`. Otherwise, Yellow checks if there's a template with the name of the current folder. Here's an example:

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("content-sidebar") ?>
    <?php $yellow->snippet("content-main") ?>
    <?php $yellow->snippet("footer") ?>

Snippets are the building blocks of your website and most customisation happens here. For example the  file `system/themes/snippets/content-main.php` shows the title and content of a page:

    <div class="content main">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    </div>

Create your own snippets. Have a look at the existing [snippets](https://github.com/datenstrom/yellow/tree/master/system/themes/snippets).

Navigation
----------
TODO... coming soon

[Next: Yellow API →](Yellow-API)