Yellow can be customised by developers.

Plugins
-------
Plugins add more features to your website. The installation of Yellow doesn't come with a lot of features. You get the most important things to build a website and can add more. For example a contact page or search. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/) you can download. 

Themes
------
The visual design of your website is defined with themes. There's a default theme for all pages. A different theme can be defined in the settings at the top of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, Yellow checks if there's a theme with the name of the current folder.

Start with a theme that you like. There are [themes](http://demo.datenstrom.se/themes/) you can download.

Templates and snippets
----------------------
The functionality of your website is defined with templates. There's a default template for all pages. A different template can be defined in the settings at the top of a page, for example `Template: default` uses the file `system/themes/templates/default.html`. Otherwise, Yellow checks if there's a template with the name of the current folder. Here's an example template:

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("content-sidebar") ?>
    <?php $yellow->snippet("content-main") ?>
    <?php $yellow->snippet("footer") ?>

Snippets are the building blocks of your website. They are small pieces of code.  You can put everything into one file, but it's more practical to split things up into snippets and reuse them later. For example the file `system/themes/snippets/content-main.php` shows the title and content of a page:

    <div class="content main">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    </div>

Create your own code with the [Yellow API](Yellow-API). Have a look at existing [snippets](https://github.com/datenstrom/yellow/tree/master/system/themes/snippets).

Custom navigation
-----------------
The navigation is one of the first things that people want to adjust. There's a default navigation which is created from top level pages. A different navigation can be defined in the settings at the top of a page, for example `Navigation: navigation` uses the file `system/themes/snippets/navigation.php`. The following options are available:

`navigation` = navigation with top level pages  
`navigation-tree` = navigation with dropdown menu   
`navigation-multilanguage` = navigation with [language selection](https://github.com/datenstrom/yellow/wiki/Language-configuration#multi-language-mode)     
`navigation-search` = search bar from the [search plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)  
`navigation-sidebar` = navigation in the sidebar 
 
You can also change the navigation snippet. Here's a navigation with external links:

```
<?php $pages = $yellow->pages->top() ?>
<?php $yellow->page->setLastModified($pages->getModified()) ?>
<div class="navigation">
<ul>
<?php foreach($pages as $page): ?>
<li><a<?php echo $page->isActive() ? " class=\"active\"" : "" ?> href="<?php echo $page->getLocation() ?>"><?php echo $page->getHtml("titleNavigation") ?></a></li>
<?php endforeach ?>
<li><a href="https://twitter.com/datenstromse">Twitter</a></li>
<li><a href="https://github.com/datenstrom">GitHub</a></li>
</ul>
</div>
<div class="navigation-banner"></div>
```

[Next: Yellow API →](Yellow-API)