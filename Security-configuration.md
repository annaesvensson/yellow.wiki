Here's how to set up a website with better security.

## Safe mode

Open `system/config/config.ini` and change `ParserSafeMode: 1`.

If you have more than one person editing a website, enable safe mode and only Markdown is possible for text formatting. This protects your website from [cross site scripting](https://en.wikipedia.org/wiki/Cross-site_scripting), but it also disables  [HTML](http://en.wikipedia.org/wiki/HTML) and [JavaScript](http://en.wikipedia.org/wiki/JavaScript) in content files.

You can test the safe mode in the [Yellow demo](http://demo.datenstrom.se/).

## Secure server

If you are editing your website in a web browser, enable [HTTPS](https://en.wikipedia.org/wiki/HTTPS) on your web server and you communicate over a secure channel. This protects your login information when using [wireless Internet](https://en.wikipedia.org/wiki/Wi-Fi), but it's not supported by all web hosting providers.

You need a web server with SSL/TLS support and valid certificate.

[Next: Yellow community →](Yellow-community)