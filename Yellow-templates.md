Yellow offers a template system to add more functionality to a website.

## Default template
The output of pages is controlled with templates. There's a default template defined in file `system/config/config.ini`. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/templates/blog.php`. If no template is defined, the default template or the name of the folder is used. Here's the default template:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

The template consists of snippets. This makes it easier to re-use the same functionality.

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

So far it's a static page. Let's add some dynamic content with help of the [Yellow API](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/api.md). You can use `$yellow->page` to replace the hardcoded page title and content:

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

Now let's add more to the template. Usually a page contains a sitename, navigation and more information:

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("title") ?></title>
</head>
<body>
<div class="sitename"><h1><?php echo $yellow->page->getHtml("sitename") ?></h1></div>
<div class="navigation">Home Services About</div>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<div class="footer">Made with Yellow</div>
</body>
</html>
```
There are [templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) you can download.

## Using snippets

Template are getting bigger over time. That's why you can put common functionality into own files called snippets and use them with `$yellow->snippet`. Here's an example:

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

## Accessing pages
There's more you can do with the [Yellow API](). You can use `$yellow->pages` to access multiples pages. Here's how you can show all pages:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<table>
<?php foreach($yellow->pages->index(true, true) as $page): ?>
<tr>
<td><a href="<?php echo $page->getLocation() ?>"><?php echo $page->getLocation() ?></a></td>
</tr>
<?php endforeach ?>
</table>
</div>
<?php $yellow->snippet("footer") ?>
```

Since the content depends on multiple pages and can change anytime, let's add headers to the page:

```php
<?php $pages = $yellow->pages->index(true, true) ?>
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("titleContent") ?></h1>
<table>
<?php foreach($pages as $page): ?>
<tr>
<td><a href="<?php echo $page->getLocation() ?>"><?php echo $page->getLocation() ?></a></td>
</tr>
<?php endforeach ?>
</table>
</div>
<?php $yellow->snippet("footer") ?>
<?php $yellow->page->header("Last-Modified: ".$pages->getModified(true)) ?>
<?php $yellow->page->header("Cache-Control: max-age=60") ?>
```
Have a look at the final result, with more information, on the [demo server](http://demo.datenstrom.se/tests/location-api).

## Congratulations

Congratulations you are now an Yellow expert!