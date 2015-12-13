Here's how to set up a website with better security.

## Secure server

If you are editing your website in a web browser, enable SSL on your web server and you communicate over a secure channel ([HTTPS](https://en.wikipedia.org/wiki/HTTPS)). This protects your login information, for example when using [wireless Internet](https://en.wikipedia.org/wiki/Wi-Fi) or mobile devices.

You need a web server with SSL/TLS support and valid certificate.

## Safe mode

Open `system/config/config.ini` and change `ParserSafeMode: 1`.

If you have more than one person editing a website, enable safe mode and only Markdown is possible for text formatting. It helps to protect your website from cross site scripting ([XSS](https://en.wikipedia.org/wiki/Cross-site_scripting)), but it also disables  [HTML](http://en.wikipedia.org/wiki/HTML) and [JavaScript](http://en.wikipedia.org/wiki/JavaScript) in content files.

You can test the safe mode in the [Yellow demo](http://demo.datenstrom.se/).

[Next: Yellow community →](Yellow-community)