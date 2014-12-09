Yellow offers benchmarking to measure the performance of a website.

Open `system/core/core.php` and add `define("DEBUG", 1);`.

Here some benchmarks on a MacBook Air, Intel Core i5 1.6 GHz. First line shows software version. Second line is a static build of the [Yellow demo](https://github.com/markseu/yellowcms-demo/) with about 75 files. Third line is the time it takes Yellow to create a [single page](https://github.com/markseu/yellowcms/blob/master/content/1-home/page.txt). 

```
Yellow 0.4.10
YellowCommandline::buildStatic time:626 ms
Yellow::request time:6 ms
```

```
Yellow 0.4.1
YellowCommandline::buildStatic time:1041 ms
Yellow::request time:6 ms
```

```
Yellow 0.3.19
YellowCommandline::buildStatic time:1310 ms
Yellow::request time:6 ms
```