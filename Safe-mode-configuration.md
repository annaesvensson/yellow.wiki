Here's how to use safe mode for your wiki or website.

Open `system/config/config.ini` and change `parserSafeMode = 1`.

If you have more than one person editing a website, enable safe mode and only Markdown is possible for text formatting. It helps to protect your website from [cross site scripting](https://en.wikipedia.org/wiki/Cross-site_scripting) (XSS), but it also disables  [HTML](http://en.wikipedia.org/wiki/HTML) and [JavaScript](http://en.wikipedia.org/wiki/JavaScript) in content files. There are situations where you don't want people to use HTML code in content files, for example to prevent `<script>alert('hello')</script>` in content files. 