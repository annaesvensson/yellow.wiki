Yellow offers an API for developers.

$yellow
-------
**[$yellow->page](#yellow-page)** is the current page  
**[$yellow->pages](#yellow-pages)** gives access to pages from file system  
**[$yellow->config](#yellow-config)** gives access to configuration  
**[$yellow->text](#yellow-text)** gives access to text strings  
**[$yellow->toolbox](#yellow-toolbox)** gives access to toolbox with helpers  
**[$yellow->plugins](#yellow-plugins)** gives access to plugins

$yellow->page
-------------
**$yellow->page->get($key)**  
Return page [meta data](#meta-data)  

**$yellow->page->getHtml($key)**  
Return page [meta data](#meta-data), HTML encoded  

**$yellow->page->getContent($rawFormat = false)**  
Return page content, HTML encoded or raw format

**$yellow->page->getHeaderExtra()**  
Return page extra header, HTML encoded

**$yellow->page->getParent()**  
Return parent page relative to current page, NULL if none

**$yellow->page->getParentTop($homeFailback = true)**  
Return top-level page for current page, NULL if none

**$yellow->page->getSiblings($showInvisible = false)**  
Return pages on the same level as current page

**$yellow->page->getChildren($showInvisible = false)**  
Return child pages relative to current page

**$yellow->page->getLocation()**  
Return absolute page location

**$yellow->page->getUrl()**  
Return page URL, with server scheme and server name

**$yellow->page->getModified($httpFormat = false)**  
Return page modification time, Unix time

**$yellow->page->getStatusCode($httpFormat = false)**  
Return page status code

**$yellow->page->error($statusCode, $pageError = "")**  
Respond with error page

**$yellow->page->clean($statusCode, $responseHeader = "")**  
Respond with status code, no page content

**$yellow->page->header($responseHeader)**  
Add page response header, HTTP format

**$yellow->page->isExisting($key)**  
Check if page [meta data](#meta-data) exists  

**$yellow->page->isError()**  
Check if page with error

**$yellow->page->isActive()**  
Check if page is within current HTTP request

**$yellow->page->isVisible()**  
Check if page is visible in navigation

**$yellow->page->isCacheable()**  
Check if page is cacheable

$yellow->pages
--------------
**$yellow->pages->find($location, $absoluteLocation = false)**  
Return one page from file system, NULL if not found

**$yellow->pages->index($showInvisible = false, $showLanguages = false, $levelMax = 0)**  
Return page collection with all pages from file system

**$yellow->pages->top($showInvisible = false)**  
Return page collection with top-level navigation

**$yellow->pages->path($location, $absoluteLocation = false)**  
Return page collection with path ancestry

**$yellow->pages->translation($location, $absoluteLocation = false, $showInvisible = false)**  
Return page collection with multiple languages

The following works for any page collection:

**$pages->filter($key, $value, $exactMatch = true)**  
Filter page collection by [meta data](#meta-data)  

**$pages->sort($key, $ascendingOrder = true)**  
Sort page collection by [meta data](#meta-data)  

**$pages->merge($input)**  
Merge page collection

**$pages->append($page)**  
Append to end of page collection

**$pages->prepend($page)**  
Prepend to start of page collection

**$pages->limit($pagesMax)**  
Limit the number of pages in page collection

**$pages->reverse()**  
Reverse page collection

**$pages->pagination($limit, $reverse = true)**  
Paginate page collection

**$pages->getPaginationPage()**  
Return current page number in pagination

**$pages->getPaginationCount()**  
Return highest page number in pagination

**$pages->getLocationPage($pageNumber)**  
Return absolute location for a page in pagination

**$pages->getLocationPrevious()**  
Return absolute location for previous page in pagination

**$pages->getLocationNext()**  
Return absolute location for next page in pagination

**$pages->getFilter()**  
Return current page filter

**$pages->getModified($httpFormat = false)**  
Return last modification time for page collection, Unix time

**$pages->first()**  
Return first page in page collection

**$pages->last()**  
Return last page in page collection

**$pages->isPagination()**  
Check if there is an active pagination

$yellow->config
---------------
**$yellow->config->get($key)**  
Return configuration

**$yellow->config->getHtml($key)**  
Return configuration, HTML encoded

**$yellow->config->getData($filterStart = "", $filterEnd = "")**  
Return configuration strings

**$yellow->config->getModified($httpFormat = false)**  
Return configuration modification time, Unix time

**$yellow->config->isExisting($key)**  
Check if configuration exists

$yellow->text
-------------
**$yellow->text->get($key)**  
Return text string

**$yellow->text->getHtml($key)**  
Return text string, HTML encoded

**$yellow->text->getData($filterStart = "", $language = "")**  
Return text strings

**$yellow->text->getModified($httpFormat = false)**  
Return text modification time, Unix time

**$yellow->text->isExisting($key)**  
Check if text string exists

$yellow->toolbox
---------------
**$yellow->toolbox->normaliseLocation($location, $pageBase, $pageLocation, $filterStrict = true)**  
Normalise location, make absolute location

**$yellow->toolbox->normaliseArgs($text, $appendSlash = true, $filterStrict = true)**  
Normalise location arguments

**$yellow->toolbox->normaliseName($text, $removePrefix = true, $removeExtension = false, $filterStrict = false)**  
Normalise file/directory/attribute name

**$yellow->toolbox->getHttpStatusFormatted($statusCode)**  
Return human readable HTTP server status

**$yellow->toolbox->getHttpTimeFormatted($timestamp)**  
Return human readable HTTP time

**$yellow->toolbox->getTextArgs($text, $optional = "-")**  
Return arguments from text string

**$yellow->toolbox->createTextDescription($text, $lengthMax, $removeHtml = true, $endMarker = "", $endMarkerText = "")**  
Create description from text string

**$yellow->toolbox->createTextKeywords($text, $keywordsMax)**  
Create keywords from text string

$yellow->plugins
----------------
**$yellow->plugins->register($name, $class, $version)**  
Register plugin

**$yellow->plugins->isExisting($name)**  
Check if plugin exists

The following events are available for plugins:

**function onLoad($yellow)**  
Handle plugin initialisation

**function onRequest($serverScheme, $serverName, $base, $location, $fileName)**  
Handle request

**function onParseMeta($page, $text)**  
Handle page meta data parsing

**function onParseContentText($page, $text)**  
Handle page content parsing of raw format

**function onParseContent($page, $text)**  
Handle page content parsing

**function onParseType($page, $name, $text, $typeShortcut)**  
Handle page custom type parsing

**function onHeaderExtra($page)**  
Handle page extra header

**function onUserPermission($location, $fileName, $users)**  
Handle permission to modify page

**function onCommandHelp()**  
Handle command help

**function onCommand($args)**  
Handle command

Meta data
---------
`title` = page title  
`titleContent` = page title shown in content  
`titleNavigation` = page title shown in navigation  
`titleHeader` = page title used in header  
`description` = page description used in header  
`keywords` = page keyword(s) used in header, comma separated  
`author` = page author(s), comma separated  
`language` = page language  
`theme` = page theme  
`template` = page template  
`parser` = page parser  
`modified` = page modification time, YYYY-MM-DD format  
`published` = page publication date, YYYY-MM-DD format  
`tag` = tag(s) for categorisation, comma separated  
`redirect` = new location or URL  
`status` = status for workflow   
`sitename` = sitename used in header and footer  
`pageRead` = URL for reading page  
`pageEdit` = URL for editing page  
`pageError` = description of page error  

Debugging
---------
Open `system/core/core.php` and change first line to `<?php define("DEBUG", 1);`
```
Yellow::sendPage Content-Type: text/html; charset=UTF-8
Yellow::sendPage Last-Modified: Fri, 14 Nov 2014 09:30:12 GMT
Yellow::sendPage template:system/templates/blogarticles.php theme:system/themes/flatsite.css parser:markdownextra
Yellow::processRequest handler:core file:content/2-blog/blog.txt
Yellow::request status:200 location:/blog/
Yellow::request time:25 ms
```

Get even more information by increasing debug level to `<?php define("DEBUG", 2);`
```
YellowConfig::load file:system/config/config.ini
YellowText::load file:system/config/language-en.ini
YellowToolbox::findFileFromLocation /blog/ -> content/2-blog/blog.txt
YellowPage::parseContent location:/blog/
YellowPages::scanChildren location:/blog/
YellowToolbox::findLocationFromFile /blog/blog-article <- content/2-blog/2013-04-07-blog-article.txt
YellowToolbox::findLocationFromFile /blog/blog-article-2 <- content/2-blog/2013-04-22-blog-article-2.txt
YellowToolbox::findLocationFromFile /blog/blog-article-3 <- content/2-blog/2013-05-01-blog-article-3.txt
YellowToolbox::findLocationFromFile /blog/blog-article-4 <- content/2-blog/2013-05-02-blog-article-4.txt
YellowToolbox::findLocationFromFile /blog/blog-article-5 <- content/2-blog/2013-05-03-blog-article-5.txt
YellowToolbox::findLocationFromFile /blog/fika-is-good-for-you <- content/2-blog/2013-06-01-fika-is-good-for-you.txt
```

The following debug levels are available:
- 1 = request information
- 2 = more information, files and folders
- 3 = lots of details, configuration 
- 4 = everything

Benchmarking
------------
Here are some Yellow benchmarks on a MacBook Air, Intel Core i5 1.6 GHz. The following shows version, static build of [Yellow demo](https://github.com/markseu/yellowcms-demo/) and [single page](https://github.com/markseu/yellowcms/blob/master/content/1-home/page.txt). 

```
Yellow 0.4.10
YellowCommandline::buildStatic time:626 ms
Yellow::request time:6 ms
```

```
Yellow 0.4.1
YellowCommandline::buildStatic time:1041 ms
Yellow::request time:6 ms
```

```
Yellow 0.3.19
YellowCommandline::buildStatic time:1310 ms
Yellow::request time:6 ms
```

Example
-------
Writing an template from scratch. Let's start with a very basic example:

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

So far it's a static HTML page. Let's add dynamic content with help of the [Yellow API](Yellow API). You can use `$yellow->page` to replace the hardcoded page title and content:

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

Let's show a better navigation with help of the [Yellow API](Yellow API). You can use `$yellow->pages` to get access to all pages in the file system:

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

Congratulations you are now an Yellow expert!