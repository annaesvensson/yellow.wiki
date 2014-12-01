Yellow offers a template system to add more functionality to a website.

## Default template
The output of pages is controlled with templates. There's a default language defined in file `system/config/config.ini`. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/templates/blog.php`. If no template is defined, the default template or the name of the folder is used. Here's the default template:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

This template consists of snippets. This makes it easier to re-use the same functionality.

## Writing a template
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

Now let's add more to the template. Usually a page contains a navigation and more information, as you can see the template is growing bigger:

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

The template is getting bigger over time. You can put common functionality into own files and use them with `$yellow->snippet`. Here's an example:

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

There are [templates](https://github.com/markseu/yellowcms-extensions/tree/master/templates) you can download.

## Using a snippet

Snippets are pieces of code. You can re-use them and pass arguments to snippets. Let's add the [breadcrumbs](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/breadcrumbs) snippet:  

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

If you want to use breadcrumbs with a different separator, add an argument to the snippet. Here's an example:  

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
Have a look at some of the existing snippets. There are [snippets](https://github.com/markseu/yellowcms-extensions/tree/master/snippets) you can download.

## Congratulations

Congratulations you are now an Yellow expert!