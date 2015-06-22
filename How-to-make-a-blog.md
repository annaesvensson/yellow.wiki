Learn how to make a [blog](https://en.wikipedia.org/wiki/Blog) with Yellow.

## Install blog

Download and install the [Yellow blog plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/blog).

Your blog is immediately available as `http://website/blog/` or `http://website/`, depending on how you configure your `content` folder. If you want the blog on your home page, rename the blog folder to '1-blog' and delete '1-home'.

The main configuration for your blog is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/datenstrom/yellow-extensions/tree/master/languages) you can download.

The visual design of your blog is defined with themes. Start with a theme that you like or create your own. There are [themes](http://demo.datenstrom.se/themes/) you can download.
 
## Writing blog pages

Have a look inside your `content` folder, there's the blog folder with all your blog pages. Open the file `2013-04-07-blog-example.txt`. You'll see settings and text of the page. You can change `Title` and other [settings](https://github.com/datenstrom/yellow/wiki/Yellow-API#meta-data) at the top of a page. Here's an example:

```
---
Title: Blog example
Published: 2013-04-07
Author: Yellow
Tag: Example
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

To create a new blog page, add a new file to the blog folder. Set `Published` and more settings at the top of a page. Dates should be written in the format [YYYY-MM-DD](Yellow-API#dates). The publishing date will be used to sort blog pages. You can use `Tag` to group similar pages together. Here's another example:

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Example, Coffee
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika?
```

Now let's add a video with the [Youtube plugin](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/youtube):

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Example, Coffee
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika?

[youtube aS52d3hcHfs]
```

Let's show the video when a visitor clicks on the blog page. You can add `[--more--]` where your want the break:

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Example, Coffee
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika? [--more--]

[youtube aS52d3hcHfs]
```

## Creating a sidebar

Your blog comes with sidebar. The sidebar is not automatically shown on blog pages. Set `Sidebar` at the top of a page, if you want to show it. Here's an example:

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Example, Coffee
Sidebar: sidebar
---
Fika is a Swedish custom. It's a social coffee break where people 
gather to have a cup of coffee or tea together. You can have fika with 
colleagues at work. You can invite your friends to fika. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika? [--more--]

[youtube aS52d3hcHfs]
```

Create the file `sidebar.txt` in your blog folder.  Here's an example sidebar:

```
---
Title: Sidebar
Status: hidden
---
Links

* [Twitter](https://twitter.com/datenstromse)
* [GitHub](https://github.com/datenstrom)
```

You can use [shortcuts](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/blog#how-to-configure-a-blog) to show information about the blog. Here's another example:

```
---
Title: Sidebar
Status: hidden
---
Recent

[blogrecent /blog/]

Archive

[blogarchive /blog/]
```

Check out the result in the [Yellow demo](https://demo.datenstrom.se/blog/).

## Blog features

* **Latest pages**: You can shows pages sorted by `Published` date
* **Tags and authors**: You can show similar pages filtered by `Tag` or `Author`
* **Mobile friendly**: Your blog works with mobile devices and desktop computers
* **Search friendly**: Your blog supports search engines and clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features

* [How to add comments to your blog](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/disqus)
* [How to add a search to your blog](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/search)
* [How to add a contact page to your blog](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/contact)
* [How to add a feed to your blog](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/feed)
* [How to make a draft page](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/draft)

[Next: How to make a wiki →](How-to-make-a-wiki)