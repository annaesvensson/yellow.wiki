Here's a working configuration for [Nginx](http://nginx.org/) web server.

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

## Nginx features
* **High performance**: Faster than Apache, especially under high load
* **Low memory usage**: Small memory consumption, ideal for static files 
* **Popular**: One of the most used web servers (according to [Netcraft](http://news.netcraft.com/archives/category/web-server-survey/))

[Next: Security configuration →](Security-configuration)