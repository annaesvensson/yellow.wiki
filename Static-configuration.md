Here's how to set up a website with static pages.

## Individual pages
You can build static pages from the [command line](https://github.com/datenstrom/yellow/wiki/Yellow-CLI). Open `system/config/config.ini` and configure `serverScheme`, `serverName` and `serverBase`. You can see the current server setting by adding a `[debug server]` shortcut to a page.

1. Open a terminal window.
2. Go to your Yellow installation, where the yellow.php is.
3. Type the following line: `php yellow.php build cache /`

This will add a static page to the cache. You can add more files to the cache. Here's another example: `php yellow.php build cache /blog/blog-example`. To clean the cache type the following line: `php yellow.php clean`.

## Static website
You can turn Yellow into a static site generator. Open `system/config/config.ini` and configure `serverScheme`, `serverName` and `serverBase`. You can see the current server setting by adding a `[debug server]` shortcut to a page.

1. Open a terminal window.
2. Go to your Yellow installation, where the yellow.php is.
3. Type the following line: `php yellow.php build /var/www/website`

This will build a complete, static website in folder `/var/www/website`. A static website doesn't need a Yellow installation anymore. Most websites, blogs and wikis can be made this way. Upload the folder to your web hosting and build a new version when needed.

## Static features
* **High performance**: Fast, especially under high load
* **Hosting friendly:** You can host your website anywhere
* **Publishing friendly:** You can create snapshots of your website
* **No software updates**: You can run your website without a CMS
* **No database**: Everything is just files and folders.

[Next: Web server configuration →](Web-server-configuration)