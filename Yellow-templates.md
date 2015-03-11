Yellow allows to make custom templates.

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

[Next: Yellow contributors →](Yellow-contributors)