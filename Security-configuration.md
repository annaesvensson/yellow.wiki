Here's how to set up a website with better security.

## Safe mode

Open `system/config/config.ini` and change `ParserSafeMode: 1`.

If you have more than one person editing a website, enable safe mode and only Markdown is possible for text formatting. This protects your website from [cross site scripting](https://en.wikipedia.org/wiki/Cross-site_scripting), but it also disables  [HTML](http://en.wikipedia.org/wiki/HTML) and [JavaScript](http://en.wikipedia.org/wiki/JavaScript) in content files.

You can test the safe mode in the [Yellow demo](http://demo.datenstrom.se/).

## User permissions

If you have more than one person editing a website, restrict [user accounts](https://github.com/datenstrom/yellow-extensions/tree/master/plugins/webinterface) and only parts of the website can be changed. This protects your website from being changed in a web browser, but it doesn't prevent changes in the file system.  

You can test the user permissions in the [Yellow demo](http://demo.datenstrom.se/), log in with `guest@guest.com` + `guest`.

## Secure server

If you edit a website in a web browser, enable [HTTPS](https://en.wikipedia.org/wiki/HTTPS) on the web server and the Internet connection will be encrypted. This protects your login information from being stolen, but it's not supported by all web hosting providers.

You need a web server with SSL/TLS and valid certificate.



[Next: Yellow community →](Yellow-community)