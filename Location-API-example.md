Yellow has an [API for developers](https://github.com/markseu/yellowcms-extensions/blob/master/documentation/english/api.md). Here's an location API example:

Template `file system/templates/testlocationapi.php`:

~~~~php
<?php if(PHP_SAPI == "cli") $yellow->page->error(500, "Static website not supported!") ?>
<?php $pages = $yellow->pages->index(true, true) ?>
<?php $yellow->snippet("header") ?>
<?php $yellow->snippet("sitename") ?>
<?php $yellow->snippet("navigation") ?>
<div class="content">
<h1><?php echo $yellow->page->getHtml("title") ?></h1>
<?php echo $yellow->page->getContent() ?>
<table>
<tr><td>Location</td><td>Parent</td><td>Children</td><td>Visible</td><td>Siblings</td><td>Navigation</td><td>Modified</td></tr>
<?php foreach($pages as $page): ?>
<tr>
<td><a href="<?php echo $page->getLocation() ?>"><?php echo $page->getLocation() ?></a></td>
<td><?php echo $page->getParent()!=NULL				? "yes" : "<span style=\"color:red\">no</span>" ?></td>
<td><?php echo count($page->getChildren(true))!=0	? "yes" : "<span style=\"color:red\">no</span>" ?></td>
<td><?php echo $page->isVisible()					? "yes" : "<span style=\"color:red\">no</span>" ?></td>
<td><?php echo count($page->getSiblings(true)) ?></td>
<td><?php echo $page->getParent()!=NULL ? $page->getParent()->getHtml("title") : $page->getHtml("title") ?></td>
<td><?php $date = date("Y-m-d", $page->getModified()); echo $date!=date("Y-m-d") ? $date : "Today" ?></td>
</tr>
<?php endforeach ?>
</table>
</div>
<?php $yellow->snippet("footer") ?>
<?php $yellow->page->header("Last-Modified: ".$pages->getModified(true)) ?>
<?php $yellow->page->header("Cache-Control: max-age=60") ?>
~~~~

Content file content/tests/location-api.txt:

~~~~
---
Title: Test location API
Template: testlocationapi
---
This page tests location API.
~~~~

Have a look at the final result on the [demo server](http://demo.datenstrom.se/tests/location-api).