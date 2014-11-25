Yellow has debug information for developers. It also offers simple benchmarking.

To enable debug mode open `system/core/core.php` and add `define("DEBUG", 1);`.

Here some benchmarks on a MacBook Air. First line shows software version. Second line is a static build of the [demo server](http://demo.datenstrom.se/) with 55 content, 32 media, 3 system files. Third line is a [single page](https://github.com/markseu/yellowcms/blob/master/content/1-home/page.txt), time it takes Yellow to create one page. 

```
Yellow 0.4.1
YellowCommandline::buildStatic time:1041 ms
Yellow::request time:6 ms

Yellow 0.3.19
YellowCommandline::buildStatic time:1310 ms
Yellow::request time:6 ms
```