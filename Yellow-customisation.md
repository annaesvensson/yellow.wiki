Yellow supports custom templates and themes.

Templates 
---------
The functionality of pages is defined with templates. You can change the default template or download one of the [Yellow templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates). 

Templates are often made from smaller building blocks called snippets. There's a default template for all pages of your website. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/templates/blog.php`. Otherwise, the name of the current folder or the default template is used. 

Themes
------
The visual design of pages is defined with themes. You can change the default theme or download one of the  [Yellow themes](https://github.com/markseu/yellowcms-extensions/tree/master/themes).

There's a default theme for all pages of your website. A different theme can be defined in the settings of a page, for example `Theme: flatsite` uses the file `system/themes/flatsite.css`. Otherwise, the name of the current folder or the default theme is used. 

Example
-------
Templates can be written with help of the [API](Yellow-API). Here's a basic example:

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

The template is getting bigger. Let's break it up into smaller blocks called [snippets](https://github.com/markseu/yellowcms/tree/master/system/snippets):

```
<?php /* Example template */ ?>
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

Congratulations you are now an Yellow expert. :smile:

[Next: Yellow API →](Yellow-API)