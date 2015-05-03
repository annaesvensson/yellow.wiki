Yellow can be extended.

Plugins
-------
Plugins add more features to your website. You get the most important things to build your website and can add more features yourself. There are [plugins](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/) you can download. 

Themes
------
The visual design of your website is defined with themes. There's a default theme for all pages of your website. A different theme can be defined in the settings of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, the name of the current folder or the default theme is used. You can change the default theme or create your own. There are [themes](http://demo.datenstrom.se/themes/) you can download. 

Snippets
--------
Snippets are the building blocks of your website. There are many snippets and most of the customisation happens here. For example the navigation snippet uses the file `system/themes/snippets/navigation.php`. There are [snippets](https://github.com/datenstrom/yellow-extensions/tree/master/snippets) you can download.

Templates 
---------
There's a default template for all pages of your website. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/themes/templates/blog.html`. Otherwise, the name of the current folder or the default template is used.

Example
-------
Templates can be written in HTML. Here's a basic example:

```
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Page title</title>
</head>
<body>
Hello world!
</body>
</html>
```

So far it's a static HTML page. Let's add content with [$yellow->page](Yellow-API#yellow-page):

```
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("titleHeader") ?></title>
</head>
<body>
<?php echo $yellow->page->getContent() ?>
</body>
</html>
```

Now it's a dynamic HTML page. Let's show a navigation with [$yellow->pages](Yellow-API#yellow-pages):

```
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("titleHeader") ?></title>
</head>
<body>
<div class="navigation">
<ul>
<?php foreach($yellow->pages->top() as $page): ?>
<li><?php echo $page->getHtml("titleNavigation") ?></li>
<?php endforeach ?>
</ul>
</div>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
</body>
</html>
```

The template is getting bigger. Let's break it up into [snippets](https://github.com/datenstrom/yellow/tree/master/system/themes/snippets):

```
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

[Next: Yellow API →](Yellow-API)