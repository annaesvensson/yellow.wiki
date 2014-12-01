Yellow offers a template system to add more functionality to a website.

## Default template
The output of pages is controlled with templates. There's a default language defined in file `system/config/config.ini`. A different template can be defined in the settings of a page, for example `Template: blog` uses the file `system/templates/blog.php`. If no template is defined, the default template or the name of the folder is used. Here's an example:

~~~~
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<?php $yellow->snippet("content") ?>
<?php $yellow->snippet("footer") ?>
~~~~

This template consists only of snippets. This makes it easier to re-use the same code in multiple templates.

## Writing a template
TODO