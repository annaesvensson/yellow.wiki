Learn how to make a wiki with Yellow and work together with multiple people.

## Install wiki

Download and install the [Yellow wiki extension](https://github.com/markseu/yellowcms-extensions/tree/master/templates/wiki).

Your wiki is available as `http://website/wiki/` or `http://website/`, depending on how you configure your content folder. If you want the wiki on your home page, rename the wiki folder to '1-wiki' and delete '1-home'. If there's no home folder then the first content folder will be used as home page.

The main configuration for your wiki is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

The visual design of your wiki is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/).

## Writing wiki pages

Have a look inside your content folder, there's a wiki folder with all your wiki pages. Open the file `wiki-page.txt`. You'll see settings and text of the page. You can change `Title` and other setting at the top of a page. Here's an example:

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
Title: Wiki page
Tag: Example
---
Yellow is for people who make websites. Create small web pages, blogs and 
wikis. The focus is on people and that it's useful for you. No database, 
no admin panel, no template engine, no upload manager, no complex 
framework. Most people don't need all of these features. Let's concentrate 
on the essential aspects and tools that work together.

Source: [Yellow documentation](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/welcome.md)
```

Have a look at the final result in the [demo wiki](http://demo.datenstrom.se/wiki/).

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
* [How to add syntax highlighting for source code](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/syntaxhighlight)
* [How to add breadcrumbs to your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/breadcrumbs)
* [How to add a user account to your wiki](https://github.com/markseu/yellowcms/wiki/How%20to%20add%20a%20user%20account)
* [How to restrict which users can edit your wiki](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/userpermissions)
* [How to enable safe mode on your wiki](https://github.com/markseu/yellowcms/wiki/Safe%20mode%20configuration)
