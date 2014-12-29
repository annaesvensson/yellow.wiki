Learn how to make a website with Yellow and make it look the way you want. 

## Install website
Download and install [Yellow](https://github.com/markseu/yellowcms/).  

Your website is immediately available. The installation of Yellow comes with two pages, 'Home' and 'About'. They are just an example to get you started, change them as you like. Content is simply text files, there's no database. You can create your website by creating files and folders.

The main configuration for your website is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

The visual design of your website is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/). 

## Writing web pages
Have a look inside your content folder, there's a home folder with your home page. Open the file `page.txt`. You'll see settings and text of the page. You can change the `Title` at the top of a page. Here's an example:

```
---
Title: Home
---
Your website works! 

You can now edit this page or use your text editor. 
```

To create a new page, add a new file to a content folder. Every folder has a text file called `page.txt` or with the name of the folder. That's the default page for a folder. You can also add additional text files. Here's another example:

```
---
Title: Welcome to the Yellow demo
---
Start by editing this website. Just give it a try. If you have to read the 
whole documentation first, then we have clearly done something wrong. The 
Yellow documentation gives you more information about how to create small 
web pages, blogs and wikis.
```

Now let's add an image (with the [image plugin](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/image)):

```
---
Title: Welcome to the Yellow demo
---
[image yellow.jpg]

Start by editing this website. Just give it a try. If you have to read the 
whole documentation first, then we have clearly done something wrong. The 
Yellow documentation gives you more information about how to create small 
web pages, blogs and wikis.
```

Let's show a different title in the navigation:

```
---
Title: Welcome to the Yellow demo
TitleNavigation: Demo
---
[image yellow.jpg]

Start by editing this website. Just give it a try. If you have to read the 
whole documentation first, then we have clearly done something wrong. The 
Yellow documentation gives you more information about how to create small 
web pages, blogs and wikis.
```

You can add more [settings](https://github.com/markseu/yellowcms/wiki/Yellow%20API#meta-data) at the top of a page. Here are typical settings:

`Title` = page title  
`TitleContent` = page title shown in content  
`TitleNavigation` = page title shown in navigation  
`TitleHeader` = page title used in header  
`Description` = page description  
`Keywords` = page keyword(s), comma separated  
`Author` = page author(s), comma separated  

Check out the result on the [demo server](http://demo.datenstrom.se/).

## Changing navigation and footer
At the top of your website is the navigation, it's automatically created from your content folders. To add something to the navigation, create a new content folder. You can sort folders by using a prefix. Only folders with a prefix are shown in the navigation.

`content/1-home/` is available as `http://website/`  
`content/2-blog/` is available as `http://website/blog/`  
`content/3-wiki/` is available as `http://website/wiki/`  
`content/4-themes/` is available as `http://website/themes/`  

On the bottom of your website is the footer, it shows sitename and more information. Open the file `system/snippets/footer.php`. Let's add the [sitemap](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap) template to the footer. Here's an example:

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

Check out the result on the [demo server](http://demo.datenstrom.se/).

## Website features
* **Multiple themes**: You can can create pages with different designs
* **Multiple templates**: You can create small web pages, blogs and wikis
* **Markdown**: You can write pages in your favorite text editor
* **Online edit**: Update any page in a web browser, go to `http://website/edit/`
* **Mobile friendly**: Your website works with mobile devices and desktop computers
* **SEO friendly**: Your website is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced
* [How to add a contact page to your website](https://github.com/markseu/yellowcms-extensions/tree/master/templates/contact)
* [How to add a sitemap to your websites](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap)
* [How to add a search to your website](https://github.com/markseu/yellowcms-extensions/tree/master/templates/search)
* [How to add a sub navigation to your website](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/navigationsub)
* [How to add icons to your website](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/fontawesome)
* [How to include multiple files on your website](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/include)
* [How to use multiple languages on your website](https://github.com/markseu/yellowcms/wiki/Language%20configuration)
* [How to use Dropbox to sync your website](https://github.com/markseu/yellowcms/wiki/How%20to%20use%20Dropbox)