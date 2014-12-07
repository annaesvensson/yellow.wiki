Learn how to use Gulp and automate things you do often.

## Install gulp
Requirements: You need a web server with SSH access and install permissions. This does not work on a shared web hosting. If unsure, check with your web hosting provider.

Download and install [node.js](http://nodejs.org/).

Download and install [gulp.js](http://gulpjs.com/):
```
npm install gulp -g
```

Install gulp locally to the project:
```
npm install gulp --save-dev
```

Install the plugins to the project:

```
npm install gulp-autoprefixer gulp-autoprefixer gulp-bless gulp-combine-media-queries gulp-concat gulp-cssjoin gulp-csso gulp-imagemin gulp-less gulp-livereload gulp-newer gulp-rename gulp-uglify gulp-util gulp-jshint --save-dev
```

Here's an explanation of what these plugins offer:

gulp-autoprefixer:
Parse CSS and add vendor prefixes to CSS rules

gulp-bless: 
Splits CSS files suitably for Internet Explorer < 10

gulp-combine-media-queries:
Combine media queries into one 

gulp-concat:
Concatenates files

gulp-cssjoin: 
Extend and join css @import loaded file

gulp-csso:
Minify CSS with CSSO

gulp-imagemin:
Minify PNG, JPEG, GIF and SVG images

gulp-less:
Less Compiler for Gulp

gulp-livereload:
Gulp plugin for livereload

gulp-newer:
Only pass through newer source files

gulp-rename:
Rename files

gulp-uglify:
Minify files with UglifyJS

gulp-util:
Utility functions for gulp plugins

gulp-jshint:
JSHint plugin for gulp

## Configuration
Now create `gulpfile.js` in the root folder of the project and add the following code:

```js
// Include main components
var gulp    = require('gulp');
var gutil   = require('gulp-util');
var lr      = require('tiny-lr');

// Include CSS components
var less    = require('gulp-less');
var prefixer = require('gulp-autoprefixer');
var csso    = require('gulp-csso');
var cmq     = require('gulp-combine-media-queries');
var cssjoin = require('gulp-cssjoin');
var bless   = require('gulp-bless');

// Include JS components
var concat  = require('gulp-concat');
var uglify  = require('gulp-uglify');
var jshint = require("gulp-jshint");

// Image components
var imagemin = require('gulp-imagemin');

// Include utilities
var path    = require('path');
var rename  = require("gulp-rename");
var notify  = require('gulp-notify');
var newer   = require('gulp-newer');
var livereload = require('gulp-livereload');
var psi     = require('psi');
var server  = lr();

//Less compilation
gulp.task('less', function () {
  gulp.src([
	  'assets/styles/less/default.less'
	])
	.pipe(cssjoin())
	.pipe(less({ paths: [ path.join(__dirname, 'less', 'includes') ] }).on('error', gutil.log))
	.pipe(cmq({log: true}))
	.pipe(prefixer('last 10 version'))
	.pipe(csso())
	.pipe(bless())
	.pipe(gulp.dest('media/styles/'))
	.pipe(livereload(server));
});

//JS compilation
gulp.task('js', function () {
  gulp.src([
	  'assets/js/source/default.js'
	])
        .pipe(jshint())
        .pipe(jshint.reporter())
	.pipe(concat('main.js'))
	.pipe(rename({suffix: '.min'}))
	.pipe(uglify({mangle: true}).on('error',gutil.log))
	.pipe(gulp.dest('media/js/'))
	.pipe(livereload(server));
});

//Image optimation
gulp.task('images', function () {
   gulp.src('assets/images/source/**/*')
	.pipe(newer('assets/images/min/'))
	.pipe(imagemin({ optimizationLevel: 5, progressive: true, interlaced: true }))
	.pipe(gulp.dest('media/images/'))
	.pipe(livereload(server));
});


//Watch for changes and run the respective compilers automatically
gulp.task('watch', function () {
  server.listen(35729, function(err){
	if (err) return console.error(err);

	gulp.watch('assets/styles/less/**/*.less', ['less']);
	gulp.watch('assets/js/**/*.js', ['js']);
	gulp.watch('assets/images/**/*', ['images']);
  });
});

//Default Task
gulp.task('default',['less', 'js', 'images']);
```

You can run `gulp watch` to run these tasks automatically.  
You can run `gulp less` to run just the 'less' task. 