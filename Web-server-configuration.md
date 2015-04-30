Here's how to set up different web servers.

## Apache

The default configuration for the [Apache](http://httpd.apache.org) web server.

```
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

## Nginx

A working configuration for the [Nginx](http://nginx.org/) web server.

```nginx
server {
    listen 80;
    server_name website.com;
    root /var/www/website/;
    charset utf-8;
    index index.html yellow.php;

    error_page 404 /error404.html;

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
        fastcgi_index  yellow.php;
        include fastcgi_params;
    }
}
```

## Web server features
* **High performance**: Fast response time, especially under high load
* **Low memory usage**: Small memory consumption, especially for static files 
* **Admin friendly**: Supports popular web servers according to [Netcraft](http://news.netcraft.com/archives/category/web-server-survey/)

[Next: Developers →](Home)