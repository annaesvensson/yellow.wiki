Learn how to make a website with Yellow and make it look the way you want. 

## Install website
Download and install [Yellow](https://github.com/markseu/yellowcms/).  

Your website is immediately available. The installation of Yellow comes with two pages, 'Home' and 'About'. They are just an example to get you started, change them as you like. Content is simply text files, there's no database. You can create your website by creating files and folders.

The main configuration for your website is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

The visual design of your website is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/). 

## Creating pages
Have a look inside your content folder, there's a home folder with your home page. Open the file `page.txt`. You'll see settings and text of the page. You can change `Title` and other setting at the top of a page. Here's an example:

```
---
Title: Home
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

Work in progress... [see Yellow documentation](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/README.md)

## Adjusting navigation and footer
Let's see how a website is put together. Open the file `system/templates/default.php`. It shows the building blocks of a regular page. Here's an example:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
``` 

At the top of your website is the navigation, it's created from your content folders. 
You can replace the navigation with the [navigationtree](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationtree), [navigationsearch](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationsearch) or [navigationsub](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationsub) snippet. You can also make your own navigation snippet. Let's add a Twitter and GitHub icon from the [Fontawesome](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/fontawesome) plugin:

```php
<div class="navigation">
<ul>
<?php foreach($yellow->pages->top() as $page): ?>
<li><a<?php echo $page->isActive() ? " class=\"active\"" : "" ?> href="<?php echo $page->getLocation() ?>"><?php echo $page->getHtml("titleNavigation") ?></a></li>
<?php endforeach ?>
<li><a href="https://twitter.com/user"><i class="fa fa-twitter"></i></a></li>
<li><a href="https://github.com/user"><i class="fa fa-github"></i></a></li>
</ul>
</div>
```

On the bottom of your website is the footer, it shows sitename and more information. You can make your own footer. Let's add the [sitemap](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap) template to the footer snippet. Here's an example:

```php
<div class="footer">
<a href="<?php echo $yellow->page->base."/" ?>">&copy; 2014 <?php echo $yellow->page->getHtml("sitename") ?></a>.
<a href="<?php echo $yellow->page->base."/sitemap/" ?>">Sitemap</a>. 
<a href="http://datenstrom.se/yellow">Made with Yellow</a>.
</div>
</div>
</body>
</html>
```

Have a look at the [demo server](http://demo.datenstrom.se/).

## Website features
* **Multiple templates**: You can create small web pages, blogs and wikis
* **Multiple themes**: You can can create pages with different designs
* **Redirect page**: You can redirect a page to a new location
* **Markdown**: You can write pages in your favorite text editor
* **Online edit**: Update any page in a web browser, go to `http://website/edit/`
* **Mobile friendly**: Your website works with mobile devices and desktop computers
* **SEO friendly**: Your website is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced
* [How to add a contact page to your website](https://github.com/markseu/yellowcms-extensions/tree/master/templates/contact)
* [How to add a sitemap to your websites](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap)
* [How to add a search to your website](https://github.com/markseu/yellowcms-extensions/tree/master/templates/search)
* [How to include multiple text files in your pages](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/include)
* [How to use multiple languages on your website](https://github.com/markseu/yellowcms/wiki/Multi%20language%20configuration)
* [How to use Dropbox to sync your website](https://github.com/markseu/yellowcms/wiki/How%20to%20use%20Dropbox)
* [How to write templates for your website](https://github.com/markseu/yellowcms/wiki/Yellow%20templates)