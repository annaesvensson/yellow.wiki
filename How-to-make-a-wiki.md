Learn how to make a [wiki](https://en.wikipedia.org/wiki/Wiki) with Yellow and work together with multiple people.

## Install wiki

Download and install the [Yellow wiki extension](https://github.com/markseu/yellowcms-extensions/tree/master/templates/wiki).

Your wiki is available as `http://website/wiki/` or `http://website/`, depending on how you configure your `content` folder. If you want the wiki on your home page, rename the wiki folder to '1-wiki' and delete '1-home'. If there's no home folder then the first folder will be used as home page.

The main configuration for your wiki is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

The visual design of your wiki is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/).

## Writing wiki pages

Have a look inside your `content` folder, there's the wiki folder with all your wiki pages. Open the file `wiki-page.txt`. You'll see settings and text of the page. You can change `Title` and other [settings](https://github.com/markseu/yellowcms/wiki/Yellow-API#meta-data) at the top of a page. Here's an example:

```
---
Title: Wiki page
Tag: Example
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

To create a new wiki page, add a new file to the wiki folder. Set `Title` and more settings at the top of a page. You can use `Tag` to group similar pages together. Here's another example:

```
---
Title: How to make good coffee
Tag: Example
---
Coffee is a beverage made from the roasted beans of the coffee plant. It's
also the greatest addiction of the modern world. It's pure awesome.

1. Start with fresh coffee. Coffee beans start losing quality immediately
after roasting and grinding. The best coffee is made from beans ground 
right after roasting. Buy your favorite coffee. Grind the beans if possible.
2. Brew a cup of coffee. Coffe is prepared with different methods and 
additional flavorings such as milk and sugar. There are Espresso, Filter 
coffee, French press, Moka pot, Turkish coffee and many more. Find out 
what's your favorite.
3. Enjoy.
```

Now let's add an image (with the [image plugin](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/image)):

```
---
Title: How to make good coffee
Tag: Example
---
[image coffee.jpg]

Coffee is a beverage made from the roasted beans of the coffee plant. It's
also the greatest addiction of the modern world. It's pure awesome.

1. Start with fresh coffee. Coffee beans start losing quality immediately
after roasting and grinding. The best coffee is made from beans ground 
right after roasting. Buy your favorite coffee. Grind the beans if possible.
2. Brew a cup of coffee. Coffe is prepared with different methods and 
additional flavorings such as milk and sugar. There are Espresso, Filter 
coffee, French press, Moka pot, Turkish coffee and many more. Find out 
what's your favorite.
3. Enjoy.
```

Let's add an image description and move the image to the right side:

```
---
Title: How to make good coffee
Tag: Example
---
[image coffee.jpg "Cup of coffee" right]

Coffee is a beverage made from the roasted beans of the coffee plant. It's
also the greatest addiction of the modern world. It's pure awesome.

1. Start with fresh coffee. Coffee beans start losing quality immediately
after roasting and grinding. The best coffee is made from beans ground 
right after roasting. Buy your favorite coffee. Grind the beans if possible.
2. Brew a cup of coffee. Coffe is prepared with different methods and 
additional flavorings such as milk and sugar. There are Espresso, Filter 
coffee, French press, Moka pot, Turkish coffee and many more. Find out 
what's your favorite.
3. Enjoy.
```

Check out the result in the [demo wiki](http://demo.datenstrom.se/wiki/).

## Wiki features
* **Recent changes**: You can show pages sorted by last modified date
* **Sorting by tag**: You can show similar pages filtered by `Tag`
* **Sorting by title**: You can show pages that start with specific letters
* **Sorting by date**: You can show pages modified at a specific month or year
* **Pagination**: Your wiki does automatically create multiple pages for long pages
* **Online edit**: Update any page in a web browser, go to `http://website/edit/`
* **Mobile friendly**: Your wiki works with mobile devices and desktop computers
* **SEO friendly**: Your wiki is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features
* [How to add a search to your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/templates/search)
* [How to add a sitemap to your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap)
* [How to add a contact page to your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/templates/contact)
* [How to add a table of contents to a wiki page](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/toc)
* [How to add syntax highlighting for source code](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/syntaxhighlight)
* [How to add breadcrumbs to your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/breadcrumbs)
* [How to restrict which users can edit your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/userpermissions)
* [How to enable safe mode on your wiki](https://github.com/markseu/yellowcms/wiki/Security-configuration)

[Next: How to add a user account →](How-to-add-a-user-account)