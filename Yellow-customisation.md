Yellow offers flexibility for designers.

Plugins
-------
Plugins add more features to your website. Yellow comes with the most important things to build your website and you can add more features yourself. For example a blog, a wiki or a search. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/) you can download. 

Themes
------
The visual design of your website is defined with themes. You can change themes or get one that you like. There's a default theme for all pages. A different theme can be defined in the settings of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, Yellow checks if there's a theme with the name of the current folder.

Start with a theme that you like. There are [themes](http://demo.datenstrom.se/themes/) you can download.

Templates and snippets
----------------------
The functionality of your website is defined with templates. Templates are created with smaller blocks called snippets. There's a default template for all pages. A different template can be defined in the settings of a page, for example `Template: default` uses the file `system/themes/templates/default.html`. Otherwise, Yellow checks if there's a template with the name of the current folder. Here's an example:

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("sitename") ?>
    <?php $yellow->snippet("navigation") ?>
    <?php $yellow->snippet("content") ?>
    <?php $yellow->snippet("footer") ?>

Snippets are the building blocks of your website and most of the customisation happens here. For example the content snippet is file `system/themes/snippets/content.php`:

    <div class="content">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    </div>

You can create your own snippets. There are [snippets](https://github.com/datenstrom/yellow-extensions/tree/master/snippets) you can download.

[Next: Yellow API →](Yellow-API)