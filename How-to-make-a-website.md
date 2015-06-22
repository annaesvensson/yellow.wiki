Learn how to make a website with Yellow. 

## Install website
Download and install [Yellow](https://github.com/datenstrom/yellow/).  

Your website is immediately available. The installation of Yellow comes with two pages, 'Home' and 'About'. They are just an example to get you started, change them as you like. You can create your website by adding more files and folders.

The main configuration for your website is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/datenstrom/yellow-extensions/tree/master/languages) you can download.

The visual design of your website is defined with themes. Start with a theme that you like or create your own. There are [themes](http://demo.datenstrom.se/themes/) you can download. 

## Writing web pages
Have a look inside your `content` folder, here are all your web pages. Open the file `content/1-home/page.txt`. You'll see settings and text of the page. You can change `Title` and other [settings](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) at the top of a page. Here's an example:

```
---
Title: Home
---
Your website works! 

You can now [edit this page] or use your text editor. 
```

To create a new page, add a new file to the home folder. Set the `Title` at the top of a page. To add something to the navigation, create a new `content` folder with a numerical prefix. The prefix will be used to sort the navigation. You can create pages in any folder. Here's another example:

```
---
Title: Welcome to the Yellow demo
---
You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

Now let's add an image with the [image plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/image):

```
---
Title: Welcome to the Yellow demo
---
[image yellow.jpg]

You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

Let's show a different title in the navigation:

```
---
Title: Welcome to the Yellow demo
TitleNavigation: Demo
---
[image yellow.jpg]

You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

You can add more [settings](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) at the top of a page. Here are typical settings:

`Title` = page title  
`TitleNavigation` = page title shown in navigation  
`Theme` = page theme  
`Template` = page template  

## Creating a sidebar

Your website comes with a sidebar. The sidebar is not automatically shown on web pages. Set `Sidebar` at the top of a page, if you want to show it. Here's an example:

```
---
Title: Welcome to the Yellow demo
TitleNavigation: Demo
Sidebar: sidebar
---
[image yellow.jpg]

You can [edit this page]. The documentation gives you more information 
about how to create small web pages, blogs and wikis.
```

Create the file `sidebar.txt` in the same folder. Here's an example sidebar:

```
---
Title: Sidebar
Status: hidden
---
Links

* [Twitter](https://twitter.com/datenstromse)
* [GitHub](https://github.com/datenstrom)
```

Check out the result in the [Yellow demo](http://demo.datenstrom.se/).

## Website features

* **Multiple plugins**: You can create small web pages, blogs and wikis
* **Multiple themes**: You can can create pages with different designs
* **Mobile friendly**: Your website works with mobile devices and desktop computers
* **Search friendly**: Your website supports search engines and clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features

* [How to add a contact page to your website](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/contact)
* [How to add a sitemap to your website](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/sitemap)
* [How to add a search to your website](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)
* [How to restrict which users can edit your website](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/userpermission)
* [How to make a draft page](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/draft)

[Next: How to make a blog →](How-to-make-a-blog)