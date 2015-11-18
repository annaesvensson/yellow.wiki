Here's how to set up different [web servers](http://news.netcraft.com/archives/category/web-server-survey/).

## Apache

The default configuration for the [Apache](http://httpd.apache.org) web server.

```apache
<IfModule mod_rewrite.c>
RewriteEngine on

# Yellow dynamic pages

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ yellow.php [L]
DirectoryIndex index.html yellow.php
RewriteRule ^(cache|content|system)/ error [L]

# Yellow static pages

RewriteCond %{REQUEST_FILENAME} -f
RewriteRule ^[^\.]+$ - [T=text/html,L]
ErrorDocument 404 /error.html
</IfModule>
```

## Lighttpd

An example configuration for the [Lighttpd](http://www.lighttpd.net) web server.

```ini
index-file.names = ("index.html", "yellow.php")
$HTTP["url"] =~ "^/cache/" {
    url.access-deny = ("")
}
$HTTP["url"] =~ "^/content/" {
    url.access-deny = ("")
}
$HTTP["url"] =~ "^/system/" {
    url.access-deny = ("")
}
url.rewrite-if-not-file = ("^/(.*)$" => "/yellow.php")
```

## Nginx

An example configuration for the [Nginx](http://nginx.org/) web server.

```nginx
server {
    listen 80;
    server_name website.com;
    root /var/www/website/;
    charset utf-8;
    index index.html yellow.php;

    error_page 404 /error.html;

    location /cache {
        rewrite ^(.*)$ /error break;
    }

    location /content {
        rewrite ^(.*)$ /error break;
    }

    location /system {
        rewrite ^(.*)$ /error break;
    }

    location / {
        if (!-e $request_filename) {
            rewrite ^/(.*)$ /yellow.php last;
            break;
        }
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index yellow.php;
        include fastcgi_params;
    }
}
```

## Static website
Yellow is a flat file CMS and a static site generator. As a static site generator, it offers a build command that you run from within a folder containing the Yellow installation and it then outputs a completely static website.

You can create pages from the [command line](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline). Open file `system/config/config.ini` and configure `ServerScheme`, `ServerName`, `ServerBase` and `ServerTime`. You can see the current settings by adding a `[debug server]` shortcut to a page.

1. Open a terminal window.
2. Go to your Yellow installation, where the `yellow.php` is.
3. Type the following line: `php yellow.php build /var/www/website`

This will build a complete, static website in folder `/var/www/website`. A static website doesn't need a Yellow installation anymore. Most websites, blogs and wikis can be made this way. Upload the folder to your web hosting and build a new version when needed.

## Caching pages
You can create a cache from the [command line](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/commandline). Open file `system/config/config.ini` and configure `ServerScheme`, `ServerName`, `ServerBase` and `ServerTime`. You can see the current settings by adding a `[debug server]` shortcut to a page.

1. Open a terminal window.
2. Go to your Yellow installation, where the `yellow.php` is.
3. Type the following line: `php yellow.php build`

This will build a cache with all static pages. You can also add individual files to the cache. Here's an example: `php yellow.php build cache /blog/blog-example`. To clean the cache type the following line: `php yellow.php clean`.

## Web server features
* **Hosting friendly:** You can host your website anywhere
* **High performance**: Web pages can be served from cache
* **Dynamic websites**: Files can be generated when needed
* **Static websites**: Files can be served without CMS
* **No database**: Everything is just files and folders.

[Next: Yellow community →](Yellow-community)