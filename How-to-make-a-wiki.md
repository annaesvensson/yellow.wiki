Learn how to make a [wiki](https://en.wikipedia.org/wiki/Wiki) and work together with multiple people.

## Install wiki

Download and install the [Yellow wiki plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/wiki).

Your wiki is available as `http://website/wiki/` or `http://website/`, depending on how you configure your `content` folder. If you want the wiki on your home page, rename the wiki folder to '1-wiki' and delete '1-home'.

The main configuration for your wiki is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/datenstrom/yellow-extensions/tree/master/languages) you can download.

The visual design of your wiki is defined with themes. You can change themes or get one that you like.  There are [themes](http://demo.datenstrom.se/themes/) you can download.

## Writing wiki pages

Have a look inside your `content` folder, there's the wiki folder with all your wiki pages. Open the file `wiki-page.txt`. You'll see settings and text of the page. You can change `Title` and other [settings](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) at the top of a page. Here's an example:

```
---
Title: Wiki page
Tag: Example
---
An example wiki page. 

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

To create a new wiki page, add a new file to the wiki folder. Set `Title` and more settings at the top of a page. You can use `Tag` to group similar pages together. Here's another example:

```
---
Title: How to make good coffee
Tag: Example, Coffee
---
Coffee is a beverage made from the roasted beans of the coffee plant.

1. Start with fresh coffee. Coffee beans start losing quality immediately 
after roasting and grinding. The best coffee is made from beans ground 
right after roasting. 
2. Brew a cup of coffee. Coffee is prepared with different methods and 
additional flavorings such as milk and sugar. There are Espresso, Filter 
coffee, French press, Moka pot, Turkish coffee and many more. Find out 
what's your favorite.
3. Enjoy.
```

The wiki shows a sidebar on all pages. Open the file `sidebar.txt` to edit it:

```
---
Title: Sidebar
Status: hidden
---
* [Recent changes](/wiki/special:changes/)  
* [Example](/wiki/tag:example/)  
```

Let's add more links to the sidebar:

```
---
Title: Sidebar
Status: hidden
---
Tools

* [Recent changes](/wiki/special:changes/)  
* [Example](/wiki/tag:example/)  
* [Coffee](/wiki/tag:coffee/)

Links

* [Twitter](https://twitter.com/datenstromse)
* [Github](https://github.com/datenstrom)
```

Check out the result in the [demo wiki](http://demo.datenstrom.se/wiki/).

## Wiki features
* **Recent changes**: You can show pages sorted by last modified date
* **Tags and titles**: You can show similar pages filtered by `Tag` or `Title`
* **Online edit**: Update any page in a web browser, go to `http://website/edit/`
* **Mobile friendly**: Your wiki works with mobile devices and desktop computers
* **SEO friendly**: Your wiki is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features
* [How to add a search to your wiki](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)
* [How to add a sitemap to your wiki](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/sitemap)
* [How to add a contact page to your wiki](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/contact)
* [How to add a table of contents to wiki pages](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/toc)
* [How to add breadcrumbs to your wiki pages](https://github.com/datenstrom/yellow-extensions/tree/master/snippets/breadcrumbs)
* [How to restrict which users can edit your wiki](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/userpermissions)

[Next: How to add a user account →](How-to-add-a-user-account)