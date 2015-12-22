Yellow can be customised by developers.

Plugins
-------
Plugins add more features to your website. Yellow concentrates on the essential aspects, on people and tools that work together. You get the most important things to make websites and can add more. For example a contact page or search. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/) you can download. 

Themes
------
Themes define the visual design of your website. There's a default theme for all pages. A different theme can be defined in the [settings](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) at the top of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Yellow checks automatically if there's a theme with the name of the current folder. There are [themes](http://demo.datenstrom.se/themes/) you can download.

Templates
---------
Templates define the functionality of your website. There's a default template for all pages. A different template can be defined in the [settings](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) at the top of a page, for example `Template: default` uses the file `system/themes/templates/default.html`. Yellow checks automatically if there's a template with the name of the current folder.

Here's an example template:

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("content-sidebar") ?>
    <?php $yellow->snippet("content-main") ?>
    <?php $yellow->snippet("footer") ?>

Snippets are the building blocks of your website. They are small pieces of code. You can put everything into one template, but it's often more practical to split things up into multiple files and reuse them. For example the file `system/themes/snippets/content-main.php` shows title and content of a page:

    <div class="content main">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    </div>

Custom template
---------------
To use a custom template set the `Template` setting at the top of a page. You can also create a template with the name of a content folder, then it will be used automatically. This allows to put PHP code into Yellow and generate any HTML code you want. 

Here's an example template file `system/themes/templates/home.html`:

    <?php $yellow->snippet("header") ?>
    <?php $yellow->snippet("content-sidebar") ?>
    <?php $yellow->snippet("content-home") ?>
    <?php $yellow->snippet("footer") ?>

Here's an example snippet file `system/themes/snippets/content-home.php`:

    <div class="content main">
    <h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
    <?php echo $yellow->page->getContent() ?>
    <?php /* Add more code here */ ?>
    </div>

Custom navigation
-----------------
To use a custom navigation set the `Navigation` setting at the top of a page. You can also create your own navigation snippet, if the snippets that come with Yellow don't fit. This allows to create any navigation you want.

The following navigation settings are available:

`Navigation: navigation` shows navigation with top level pages  
`Navigation: navigation-tree` shows navigation with dropdown menu   
`Navigation: navigation-multilanguage`  shows navigation with [language selection](https://github.com/datenstrom/yellow/wiki/Language-configuration#multi-language-mode)   
`Navigation: navigation-search`  shows search bar from the [search plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)  
`Navigation: navigation-sidebar` shows navigation in the sidebar  

Here's an example snippet file `system/themes/snippets/navigation.php`:

    <?php $pages = $yellow->pages->top() ?>
    <?php $yellow->page->setLastModified($pages->getModified()) ?>
    <div class="navigation">
    <ul>
    <?php foreach($pages as $page): ?>
    <li><a<?php echo $page->isActive() ? " class=\"active\"" : "" ?> href="<?php echo $page->getLocation() ?>"><?php echo $page->getHtml("titleNavigation") ?></a></li>
    <?php endforeach ?>
    <?php /* Add more code here */ ?>
    </ul>
    </div>
    <div class="navigation-banner"></div>

Custom sidebar
--------------
To use a custom sidebar add the file `sidebar.txt` to a content folder. The sidebar is automatically shown on all pages in the same folder. If you want a page with a different sidebar, set the `Sidebar` setting at the top of a page. 

Here's an example sidebar file `content/1-home/sidebar.txt`:

```
---
Title: Sidebar
Status: hidden
---
Links

* [Twitter](https://twitter.com/datenstromse)
* [GitHub](https://github.com/datenstrom)
```

[Next: Yellow API →](Yellow-API)
