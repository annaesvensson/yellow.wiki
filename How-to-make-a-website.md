Learn how to make a website and make it look the way you want. 

## Install website
Download and install [Yellow](https://github.com/markseu/yellowcms/).  

Your website is immediately available. The installation of Yellow comes with two pages, 'Home' and 'About'. They are just an example to get you started, change them as you like. Content is simply text files, there's no database. You can create your website by creating files and folders. All content folders are available on your website.

The visual design of your blog is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/).

## Creating pages
TODO. [See Yellow documentation](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/README.md)

## Adjusting navigation
The website navigation is something that you might want to change. The navigation is automatically created from your content folders and shown at the top of a page. Open the file 'system/templates/default.php'. Here's an example:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
``` 

It shows the building blocks of a page. You can replace the navigation snippet with another one. One possibility is the [navigationtree](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationtree) snippet, which can be used to create menus. You can also add more snippets to a template, such as the [navigationsearch](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationsearch) or is the [navigationsub](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationsub) snippet. Here's another example:

```php
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("navigationsearch") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
```

You can also make your own navigation snippet. Let's add a Twitter and GitHub icon. Let's take icons from the [Fontawesome](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/fontawesome) plugin, then the navigation snippet looks like this:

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

Lot's of stuff you can do.

## Website features
* **Error page**: Your can show an error page in case something is missing
* **Redirect page**: You can redirect a page to a new location
* **Static pages**: Your website can be served without CMS
* **Markdown**: You can write pages in your favorite text editor
* **Responsive**: Your website works on mobiles, tablets and any other device
* **Online edit**: Update any page in a web browser, go to `http://website/edit/`
* **SEO friendly**: Your website is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced
* [How to add a contact page to your website](https://github.com/markseu/yellowcms-extensions/tree/master/templates/contact)
* [How to add a sitemap to your websites](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap)
* [How to add a search to your website](https://github.com/markseu/yellowcms-extensions/tree/master/templates/search)
* [How to use multiple languages on your website](https://github.com/markseu/yellowcms/wiki/Multi%20language%20configuration)
* [How to use Dropbox to sync your website](https://github.com/markseu/yellowcms/wiki/How%20to%20use%20Dropbox)
* [How to add a user account to your website](https://github.com/markseu/yellowcms/wiki/User%20account%20configuration)
* [How to restrict which users can edit your website](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/userpermissions)
* [How to write templates for your website](https://github.com/markseu/yellowcms/wiki/Yellow%20templates)