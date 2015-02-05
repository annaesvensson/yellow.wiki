Yellow offers an API for developers.

Yellow objects
--------------
**[$yellow->page](#yellow-page)** gives access to current page  
**[$yellow->pages](#yellow-pages)** gives access to pages from file system  
**[$yellow->config](#yellow-config)** gives access to configuration  
**[$yellow->text](#yellow-text)** gives access to text strings  
**[$yellow->plugins](#yellow-plugins)** gives access to plugins  
**[$yellow->toolbox](#yellow-toolbox)** is a toolbox with helpers  

Yellow page
-----------
The following gives access to current page:

**$yellow->page->get($key)**  
Return page [meta data](#meta-data)  

**$yellow->page->getHtml($key)**  
Return page [meta data](#meta-data), HTML encoded  

**$yellow->page->getDate($key, $dateFormat = "")**  
Return page [meta data](#meta-data) as human readable date  

**$yellow->page->getContent($rawFormat = false)**  
Return page content, HTML encoded or raw format

**$yellow->page->getHeaderExtra()**  
Return page extra header, HTML encoded

**$yellow->page->getParent()**  
Return parent page relative to current page, NULL if none

**$yellow->page->getParentTop($homeFailback = true)**  
Return top-level page for current page, NULL if none

**$yellow->page->getSiblings($showInvisible = false)**  
Return [page collection](#yellow-page-collection) with pages on the same level as current page

**$yellow->page->getChildren($showInvisible = false)**  
Return [page collection](#yellow-page-collection) with child pages relative to current page

**$yellow->page->getLocation()**  
Return absolute page location

**$yellow->page->getUrl()**  
Return page URL, with server scheme and server name

**$yellow->page->getModified($httpFormat = false)**  
Return page content modification date, Unix time or HTTP format

**$yellow->page->getLastModified($httpFormat = false)**  
Return last modification date, Unix time or HTTP format

**$yellow->page->getStatusCode($httpFormat = false)**  
Return page status code, number or HTTP format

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

Yellow page collection
----------------------
The following is available for a collection of pages:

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

**$pages->shuffle()**  
Randomize page collection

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
Return page collection modification date, Unix time or HTTP format

**$pages->first()**  
Return first page in page collection

**$pages->last()**  
Return last page in page collection

**$pages->isPagination()**  
Check if there is an active pagination

Yellow pages
------------
The following gives access to pages from file system:

**$yellow->pages->find($location, $absoluteLocation = false)**  
Return one page from file system, NULL if not found

**$yellow->pages->index($showInvisible = false, $showMulti = false, $levelMax = 0)**  
Return [page collection](#yellow-page-collection) with all pages from file system

**$yellow->pages->top($showInvisible = false)**  
Return [page collection](#yellow-page-collection) with top-level navigation

**$yellow->pages->path($location, $absoluteLocation = false)**  
Return [page collection](#yellow-page-collection) with path ancestry

**$yellow->pages->multi($location, $absoluteLocation = false, $showInvisible = false)**  
Return [page collection](#yellow-page-collection) with multiple languages

Yellow config
-------------
The following gives access to configuration:

**$yellow->config->get($key)**  
Return configuration

**$yellow->config->getHtml($key)**  
Return configuration, HTML encoded

**$yellow->config->getData($filterStart = "", $filterEnd = "")**  
Return configuration strings

**$yellow->config->getModified($httpFormat = false)**  
Return configuration modification date, Unix time or HTTP format

**$yellow->config->isExisting($key)**  
Check if configuration exists

Yellow text
-----------
The following gives access to text strings:

**$yellow->text->get($key)**  
Return text string

**$yellow->text->getHtml($key)**  
Return text string, HTML encoded

**$yellow->text->getData($filterStart = "", $language = "")**  
Return text strings

**$yellow->text->getDateFormatted($timestamp, $format)**  
Return text string with human readable date, [custom date](http://php.net/manual/en/function.date.php) format  

**$yellow->text->getModified($httpFormat = false)**  
Return text modification date, Unix time or HTTP format

**$yellow->text->isLanguage($language)**  
Check if language exists

**$yellow->text->isExisting($key, $language = "")**  
Check if text string exists

Yellow plugins
--------------
The following gives access to plugins:

**function onLoad($yellow)**  
Handle plugin initialisation

**function onRequest($serverScheme, $serverName, $base, $location, $fileName)**  
Handle request

**function onParseMeta($page, $text)**  
Handle page [meta data](#meta-data) parsing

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

**$yellow->plugins->register($name, $class, $version)**  
Register plugin

**$yellow->plugins->get($name)**  
Return plugin object

**$yellow->plugins->getModified($httpFormat = false)**  
Return plugins modification date, Unix time or HTTP format

**$yellow->plugins->isExisting($name)**  
Check if plugin exists

Yellow toolbox
--------------
The following helpers are available:

**$yellow->toolbox->normaliseLocation($location, $pageBase, $pageLocation, $filterStrict = true)**  
Normalise location, make absolute location

**$yellow->toolbox->normaliseArgs($text, $appendSlash = true, $filterStrict = true)**  
Normalise location arguments

**$yellow->toolbox->normaliseName($text, $removePrefix = true, $removeExtension = false, $filterStrict = false)**  
Normalise file/directory/attribute name

**$yellow->toolbox->getHttpStatusFormatted($statusCode)**  
Return human readable HTTP server status

**$yellow->toolbox->getHttpDateFormatted($timestamp)**  
Return human readable HTTP date

**$yellow->toolbox->getTextArgs($text, $optional = "-")**  
Return arguments from text string

Yellow debugging
----------------
Open `system/core/core.php` and change first line to `<?php define("DEBUG", 1);`
```
Yellow::sendPage Content-Type: text/html; charset=UTF-8
Yellow::sendPage Content-Modified: Fri, 30 Jan 2015 09:30:12 GMT
Yellow::sendPage Last-Modified: Mon, 02 Feb 2015 13:19:03 GMT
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

* 1 = request information
* 2 = more information, files and folders
* 3 = lots of details, configuration 
* 4 = everything, hardcore

Date format
-----------
Dates should be written in the format:

`YYYY-MM-DD` = starting with the year, e.g. `2013-04-07`  
`YYYY-MM-DD HH:MM:SS` = date and time, e.g. `2013-04-07 11:30:00`  

When dates are displayed on a page they will be converted to a language specific format.

Meta data
---------
The following page settings are available:

`title` = page title  
`titleContent` = page title shown in content, minus sign (-) to show no title  
`titleNavigation` = page title shown in navigation  
`titleHeader` = page title used in header  
`description` = page description  
`keywords` = page keyword(s), comma separated  
`author` = page author(s), comma separated  
`language` = page language  
`theme` = page theme  
`template` = page template  
`parser` = page parser  
`modified` = page modification date, [YYYY-MM-DD](#date-format) format  
`published` = page publication date, [YYYY-MM-DD](#date-format) format  
`tag` = tag(s) for categorisation, comma separated  
`redirect` = new location or URL  
`robots` = robots meta data, comma separated  
`status` = status for workflow   
`sitename` = sitename used in header and footer  
`pageRead` = URL for reading page  
`pageEdit` = URL for editing page  
`pageError` = description of page error  

Template example
----------------
Here's how to write a page template from scratch. Let's start with a very basic example:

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

So far it's a static HTML page. Let's add dynamic content with [$yellow->page](#yellow-page):

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("titleHeader") ?></title>
</head>
<body>
<?php echo $yellow->page->getContent() ?>
</body>
</html>
```

Now let's add more to the template. The page gets a sitename, navigation and footer:

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("titleHeader") ?></title>
</head>
<body>
<div class="sitename"><?php echo $yellow->page->getHtml("sitename") ?></div>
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

There's room for improvements. Let's show a better navigation with [$yellow->pages](#yellow-pages):

```php
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title><?php echo $yellow->page->getHtml("titleHeader") ?></title>
</head>
<body>
<div class="sitename"><?php echo $yellow->page->getHtml("sitename") ?></div>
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

The template is getting bigger. Let's break it up into smaller pieces called [snippets](https://github.com/markseu/yellowcms/tree/master/system/snippets):

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

There are snippets you can download. Let's add the [breadcrumbs snippet](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/breadcrumbs):  

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("breadcrumbs") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

If you want breadcrumbs with a different separator, pass an argument to the snippet:  

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("breadcrumbs", ":") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

Congratulations you are now an Yellow expert. :smile:

[Next: Yellow CLI →](Yellow-CLI)