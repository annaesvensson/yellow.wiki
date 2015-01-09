Learn how to make a [blog](https://en.wikipedia.org/wiki/Blog) with Yellow and write about the things you like.

## Install blog

Download and install the [Yellow blog extension](https://github.com/markseu/yellowcms-extensions/tree/master/templates/blog).

Your blog is available as `http://website/blog/` or `http://website/`, depending on how you configure your `content` folder. If you want the blog on your home page, rename the blog folder to '1-blog' and delete '1-home'. If there's no home folder then the first folder will be used as home page.

The main configuration for your blog is file `system/config/config.ini`. You can define the default settings of your website here. For a new installation you should set sitename, author and language. There are [languages](https://github.com/markseu/yellowcms-extensions/tree/master/languages) you can download.

The visual design of your blog is defined with themes. You can change the default theme or select one of the [Yellow themes](http://demo.datenstrom.se/themes/).
 
## Writing blog articles

Have a look inside your `content` folder, there's the blog folder with all your blog articles. Open the file `2013-04-07-blog-article.txt`. You'll see settings and text of the page. You can change `Title` and other [settings](https://github.com/markseu/yellowcms/wiki/Yellow-API#meta-data) at the top of a page. Here's an example:

```
---
Title: Blog article
Published: 2013-04-07
Author: Yellow
Tag: Example
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo. 
```

To create a new blog article, add a new file to the blog folder. Set `Published` and more settings at the top of an article. Dates should be written in the format [YYYY-MM-DD](http://en.wikipedia.org/wiki/ISO_8601). The publishing date will be used to sort blog articles. You can also use `Tag` to group similar articles together. Here's another example:

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Fika
---
Fika (*pronounced fee-kaa*) is a Swedish custom. It's a social coffee break
where people gather to have a cup of coffee or tea together. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika?
```

Now let's add a video (with the [Youtube plugin](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/youtube)):

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Fika
---
Fika (*pronounced fee-kaa*) is a Swedish custom. It's a social coffee break
where people gather to have a cup of coffee or tea together. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika?

[youtube aS52d3hcHfs]
```

Let's show the video only when a visitor clicks on the blog article. We add `[--more--]` where we want the break:

```
---
Title: Fika is good for you
Published: 2013-06-01
Author: Yellow
Tag: Fika
---
Fika (*pronounced fee-kaa*) is a Swedish custom. It's a social coffee break
where people gather to have a cup of coffee or tea together. Fika is such 
an important part of life in Sweden that it is both a verb and a noun. 
Do you fika? [--more--]

[youtube aS52d3hcHfs]
```

Check out the result in the [demo blog](https://demo.datenstrom.se/blog/).

## Blog features
* **Latest articles**: The blog start page shows articles sorted by `Published` date
* **Sorting by tag**: You can show similar articles filtered by `Tag`
* **Sorting by author**: You can show all articles for an `Author`
* **Sorting by date**: You can show articles for a specific month or year
* **Pagination**: Your blog does automatically create multiple pages for long pages
* **Online edit**: Update any article in a web browser, go to `http://website/edit/`
* **Mobile friendly**: Your blog works with mobile devices and desktop computers
* **SEO friendly**: Your blog is search engine friendly and uses clean-URLs
* **No database**: Everything is just files and folders.

## Advanced features
* [How to add comments to your articles](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/disqus)
* [How to add a feed to your articles](https://github.com/markseu/yellowcms-extensions/tree/master/templates/feed)
* [How to add a sitemap to your articles](https://github.com/markseu/yellowcms-extensions/tree/master/templates/sitemap)
* [How to add a search to your blog](https://github.com/markseu/yellowcms-extensions/tree/master/templates/search)
* [How to add a contact page to your blog](https://github.com/markseu/yellowcms-extensions/tree/master/templates/contact)
* [How to add syntax highlighting for source code](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/syntaxhighlight)
* [How to add an archive to your blog](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/blogarchive)
* [How to add a tag cloud to your blog](https://github.com/markseu/yellowcms-extensions/tree/master/snippets/blogtagcloud)
* [How to make a draft page](https://github.com/markseu/yellowcms-extensions/tree/master/plugins/draft)

[Next: How to make a website →](How-to-make-a-website)