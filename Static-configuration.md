Here's how to set up a website with static pages.

## Individual pages
This option is best when you want to cache individual pages.

1. Open a terminal window.
2. Go to your Yellow installation, where the yellow.php is.
3. Type the following line: `php yellow.php build cache /`

This will add a static page to the cache. You can add more files to the cache. Here's another example: `php yellow.php build cache /blog/blog-article`. To clean the cache type the following line: `php yellow.php clean`.

## Static website
You can turn Yellow into a static site generator and don't need a CMS anymore.

1. Open a terminal window.
2. Go to your Yellow installation, where the yellow.php is.
3. Type the following line: `php yellow.php build /var/www/website`

This will build a static website in folder `/var/www/website`.  Yellow will tell you when something goes wrong. A static website does not need a Yellow installation anymore, you can upload it to your web hosting and build a new version when needed.

## Static features
* **High performance**: Fast, especially under high load
* **Hosting friendly:** You can host your website anywhere
* **No CMS needed**: You can run a website without CMS
* **No database**: Everything is just files and folders.

[Next: Developers →](Home)