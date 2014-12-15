Yellow can be controlled with templates.

## About templates
The output of pages is controlled with templates. There's a default template defined in file `system/config/config.ini`. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/templates/blog.php`. If no template is defined, the default template or the name of the folder is used. Templates can generate web pages and other things. 

The default template for your website is file `system/templates/default.php`. You can change the output of your website here. Developers can write their own templates. There are [templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) you can download.

## Writing templates
Let's start with a very basic example:

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Page title</title>
</head>
<body>
Hello world!
</body>
</html>
```

So far it's a static HTML page. Let's add dynamic content with help of the [Yellow API](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/api.md). You can use `$yellow->page` to replace the hardcoded page title and content:

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("title") ?></title>
</head>
<body>
<?php echo $yellow->page->getContent() ?>
</body>
</html>
```

Now let's add more to the template. Usually a page contains a navigation and a footer:

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("title") ?></title>
</head>
<body>
<div class="navigation">
<ul>
<li>Home</li> 
<li>About</li>
</ul>
</div>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<div class="footer">Made with Yellow</div>
</body>
</html>
```

Let's show a better navigation with help of the [Yellow API](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/api.md). You can use `$yellow->pages` to get access to all pages in the file system:

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("title") ?></title>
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
<div class="footer">Made with Yellow</div>
</body>
</html>
```

## Using snippets

Template are getting bigger over time. That's why you can break them up into smaller pieces called snippets and use them with `$yellow->snippet`. Here's an example:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<?php $yellow->snippet("footer") ?>
```

Let's add the [breadcrumbs](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/breadcrumbs) snippet:  

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("breadcrumbs") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<?php $yellow->snippet("footer") ?>
```

If you want breadcrumbs with a different separator, pass an argument to the snippet:  

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("breadcrumbs", ":") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<?php $yellow->snippet("footer") ?>
```
There are [snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) you can download.

## Congratulations

Congratulations you are now an Yellow expert!