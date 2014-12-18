Yellow offers debugging information for developers.

Open `system/core/core.php` and change first line to `<?php define("DEBUG", 1);`.

## Debug levels

Here's an example output from requesting a page:
```
Yellow::sendPage Content-Type: text/html; charset=UTF-8
Yellow::sendPage Last-Modified: Fri, 14 Nov 2014 09:30:12 GMT
Yellow::sendPage template:system/templates/blogarticles.php theme:system/themes/flatsite.css parser:markdownextra
Yellow::processRequest handler:core file:content/2-blog/blog.txt
Yellow::request status:200 location:/blog/
Yellow::request time:25 ms
```

You get more information by increasing debug level, for example `<?php define("DEBUG", 2);`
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

## Benchmarks

Here are some benchmarks on a MacBook Air, Intel Core i5 1.6 GHz. First line shows software version. Second line is a static build of the [Yellow demo](https://github.com/markseu/yellowcms-demo/) with about 75 files. Third line is the time it takes Yellow to create a [single page](https://github.com/markseu/yellowcms/blob/master/content/1-home/page.txt). 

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