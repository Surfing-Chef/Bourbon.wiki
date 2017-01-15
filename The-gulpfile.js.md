#Creating the gulpfile.js

###For this project:  

|   |   |
|---|---|  
| ***gulp-plumber*** | prevent pipes from breaking caused by errors from gulp plugins |
| ***gulp-uglify*** | minify js files |
| ***gulp-rename***|ename js files|
| ***gulp-compass***|add Compass and Sass support|
| ***gulp-autoprefixer***|prefix CSS|
| ***del***|delete files and folders using globs|
| ***gulp-browser-sync***|add live ***CSS reload and browser syncing|
| ***gulp-connect-php***|opens up a PHP server running on localhost|
  
- Navigate to the project folder root and enter the following command:
```console
>npm install gulp-plumber gulp-uglify gulp-rename gulp-compass gulp-autoprefixer del gulp-browser-sync gulp-connect-php --save-dev
``` 
This installs the plugins to the project file and includes them in the package.json.  

- Now installed, the gulpfile will put the installed plugins to work:
```javascript
// REQUIRED
var gulp = require('gulp'),
    uglify = require('gulp-uglify'),
    compass = require('gulp-compass'),
    browserSync = require('browser-sync'),
    reload = browserSync.reload,
    php = require('gulp-connect-php'),
    plumber = require('gulp-plumber'),
    autoprefixer = require('gulp-autoprefixer'),
    rename = require('gulp-rename');

// NAMED TASKS
// Scripts Task - tasks related to js
gulp.task('scripts', function(){
  gulp.src(['dev/js/**/*.js', '!dev/js/**/*.min.js'])
  .pipe(plumber())
  .pipe(rename({suffix:'.min'}))
  .pipe(uglify())
  .pipe(gulp.dest('dev/js'))
  .pipe(reload({stream: true}));

});

// Compass/Sass Tasks - tasks related to sc scss and css
gulp.task('compass', function(){
  gulp.src('dev/sass/**/*.scss')
  .pipe(plumber())
  .pipe(compass({
    config_file: 'config.rb',
    css: 'dev/css',
    sass: 'dev/sass'
  }))
    .pipe(autoprefixer('last 2 versions'))
    .pipe(gulp.dest('dev/css/'))
    .pipe(reload({stream: true}));
});

// PHP Tasks - tasks related to php
gulp.task('php', function(){
  php.server({
    base: './',
    port: 8010,
    keepalive: true
  });
});

// HTML Tasks - tasks related to html
gulp.task('html', function(){
  gulp.src('./')
  .pipe(reload({stream: true}));
});

// Browser-Sync Tasks - tasks related to browser-sync
gulp.task('browser-sync', function(){
  browserSync({
    proxy: 'http://localhost/underscores-dev/',
    files: ['**/*.php']
  });
});

// Watch Task - watch files and folders for changes
gulp.task('watch', function(){
  gulp.watch('dev/js/**/*.js', ['scripts']);
  gulp.watch('dev/sass/**/*.scss', ['compass']);
  gulp.watch('**/*.php', ['php']);
});

// Default Task - runs specified tasks asynchronously
gulp.task('default', ['scripts', 'compass', 'html', 'php', 'browser-sync', 'watch']);
```
Because WordPress themes - like Underscores - uses **PHP** to generate most **HTML**, there are a few extra named tasks required for the proper reload and ***browsersync*** to function.  The **gulpfile** detailed above includes these tasks.  The [Tutorial Link](https://github.com/Surfing-Chef/underscores-boilerplate/wiki/Creating-the-Gulpfile) below outlines a non-php version, starting at about 23:50. 
 
 
####Glob Reference Links
A **[Glob](https://en.wikipedia.org/wiki/Glob_(programming))** is a way of ***matching patterns using wildcard characters***.  

https://github.com/isaacs/node-glob  
https://github.com/isaacs/minimatch  
http://www.smashingmagazine.com/2014/06/11/building-with-gulp/

####browsersync
[browsersync.io](https://browsersync.io/)  
[browsersync.io/docs/gulp](https://browsersync.io/docs/gulp
)  
[Using PHP and browserSync](https://fettblog.eu/php-browsersync-grunt-gulp/)