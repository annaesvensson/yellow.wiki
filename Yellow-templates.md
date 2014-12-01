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

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("title") ?></title>
</head>
<body>
<div class="sitename"><h1><?php echo $yellow->page->getHtml("sitename") ?></h1></div>
<div class="navigation">Home Services About</div>
<div class="content">
<h1><?php echo $yellow->page->getHtml("title") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<div class="footer"><a href="http://datenstrom.se/yellow">Made with Yellow</a>.</div>
</body>
</html>
```

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("title") ?></h1>
<?php echo $yellow->page->getContent() ?>
</div>
<?php $yellow->snippet("footer") ?>

```

Congratulations you are now an Yellow expert.