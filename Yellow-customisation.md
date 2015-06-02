Yellow is flexible.

Plugins
-------
Plugins add more features to your website. The installation of Yellow doesn't come with a lot of features. You get the most important things to build a website and can add more. For example a contact page or search. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/) you can download. 

Themes
------
The visual design of your website is defined with themes. There's a default theme for all pages. A different theme can be defined in the settings at the top of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, Yellow checks if there's a theme with the name of the current folder.

Start with a theme that you like. There are [themes](http://demo.datenstrom.se/themes/) you can download.

Templates and snippets
----------------------
The functionality of your website begins with templates. There's a default template for all pages. A different template can be defined in the settings at the top of a page, for example `Template: default` uses the file `system/themes/templates/default.html`. Otherwise, Yellow checks if there's a template with the name of the current folder. Here's an example template:

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("content-sidebar") ?>
    <?php $yellow->snippet("content-main") ?>
    <?php $yellow->snippet("footer") ?>

Snippets are the building blocks of your website. They are small pieces of code.  You could put everything into one file, but it's often more practical to split it up into snippets and reuse them. For example the file `system/themes/snippets/content-main.php` shows the title and content of a page:

    <div class="content main">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    </div>

Create your own templates with the [Yellow API](Yellow-API). Have a look at existing [snippets](https://github.com/datenstrom/yellow/tree/master/system/themes/snippets).

Navigation
----------
The navigation is one of the first things that people want to customise. TODO... 

[Next: Yellow API →](Yellow-API)