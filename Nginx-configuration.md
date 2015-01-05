Here's a working configuration for [Nginx](http://nginx.org/) web server.

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/example/;
    charset utf-8;
    index index.php index.html index.htm yellow.php;

    error_page 404 /error404.html;

    location /content {
        rewrite ^(.*)$ /error404 break;
    }

    location /system {
        rewrite ^(.*)$ /error404 break;
    }

    location / {
        if (!-e $request_filename){
            rewrite ^/robots.txt$ /system/config/robots.txt break;
        }

        if (!-e $request_filename){
            rewrite ^/media/plugins/(core-.+) /system/core/$1 break;
        }

        if (!-e $request_filename){
            rewrite ^/media/plugins/(.+) /system/plugins/$1 break;
        }

        if (!-e $request_filename){
            rewrite ^/media/themes/(.+) /system/themes/$1 break;
        }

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
* **High performance**: faster than Apache, especially under high load
* **Low memory usage**: small memory consumption, ideal for static files 
* **Popular**: one of the most used web servers (according to Netcraft)

[Next: Security configuration →](Security-configuration)