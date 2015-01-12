Here's how to set up a website with better security.

## Secure connection

Open `system/config/config.ini` and change `webinterfaceServerScheme = https`.

**Important:** You need a web server with SSL support and valid certificate. If unsure, check with your web hosting provider.

If you are editing your website in a web browser, enable secure connection and your browser communicates over a secure channel ([HTTPS](https://en.wikipedia.org/wiki/HTTP_Secure)). This will protect your login information, for example when using a wireless Internet ([WI-FI](https://en.wikipedia.org/wiki/Wi-Fi)).

## Safe mode

Open `system/config/config.ini` and change `parserSafeMode = 1`.

If you have more than one person editing a website, enable safe mode and only Markdown is possible for text formatting. It helps to protect your website from cross site scripting ([XSS](https://en.wikipedia.org/wiki/Cross-site_scripting)), but it also disables  [HTML](http://en.wikipedia.org/wiki/HTML) and [JavaScript](http://en.wikipedia.org/wiki/JavaScript) in content files. There are situations where you don't want people to use HTML code in content files, for example to prevent `<script>alert('hello')</script>` in content files. 

You can test the safe mode on the [demo server](http://demo.datenstrom.se/).

## Security features
* **HTTPS only**: You can enable secure connection on your web server
* **HTML filter**: You can disable HTML code and entities in content files
* **Script filter**: You can remove JavaScript, VBscript and obfuscations 
* **Link filter**: You can restrict links to http/https/ftp/mailto protocol
* **Secure login**: Passwords are stored with bcrypt per default 
* **No default login**: For your own security there's no default user

[Next: Static configuration →](Static-configuration)