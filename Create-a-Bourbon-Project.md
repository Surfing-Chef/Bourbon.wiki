###Create a Bourbon Project
####Setting up Bourbon, Bitters and Neat

####Folders and File Structure

- Navigate the terminal path into the **0-plugins** folder and install bourbon, bitters and neat:
```console
>bourbon install
Bourbon files installed to bourbon/

>bitters install
Bitters files installed to base/base

>neat install
Neat files installed to neat/

>
```


- Create a new file in the **0-plugins** directory called **_dir-plugins.scss** and import the installed plugins:
```css
@import "bourbon/bourbon";
@import "neat/neat";
@import "base/base";      // bitters
```

- Create a new **`styles.scss`** file in root of the **`_`** folder with the following markup (also from the [Gist](https://gist.github.com/Surfing-Chef/d829975e9411e6c121ce30ddab7e30d2)):
```css
/*!
Theme Name: Bourbon Boilerplate
Theme URI: https://github.com/Surfing-Chef/underscores-boilerplate/tree/Surfing-Chef-4.0
Author: Surfing Chef
Author URI: http://surfing-chef@surfing-chef.com
Description: A WordPress theme built using Sass, Bourbon, Bitters, Neat and Refills
Version: 1.0.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: bourbonboilerplate
Tags:Wordpress, Sass, Bourbon, Bitters, Neat, Refills
This theme, like WordPress, is licensed under the GPL.
Use it to make something cool, have fun, and share what you've learned with others.

Underscores Boilerplate is based on Underscores http://underscores.me/, (C) 2012-2016 Automattic, Inc.
Underscores is distributed under the terms of the GNU GPL v2 or later.

Normalizing styles have been helped along thanks to the fine work of
Nicolas Gallagher and Jonathan Neal http://necolas.github.com/normalize.css/
*/

/*--------------------------------------------------------------
>>> TABLE OF CONTENTS:
----------------------------------------------------------------
# Normalize
# Plugins

/*--------------------------------------------------------------
# Normalize
--------------------------------------------------------------*/
@import "normalize";

/*--------------------------------------------------------------
# Plugins
--------------------------------------------------------------*/
@import "0-plugins/dir-plugins";

```
- Add a *'directory scss'* file to each of the folders in the **`_`** folder. File structure looks like this:
```console
>_
  >0-plugins
      >0-plugins
      >1-base
      >2-bourbon
      >3-neat
      _dir-plugins.scss
  >1-base
      _dir-base.scss
  >2-modules
      _dir-modules.scss
  >3-layouts
      _dir-layouts.scss
  _normalize.scss
  style.scss
```
- And add imports to the style.scss:
```css
/*--------------------------------------------------------------
# Plugins
--------------------------------------------------------------*/
@import "0-plugins/dir-plugins";
@import "1-base/dir-base";
@import "2-modules/dir-modules";
@import "3-layouts/dir-layouts";

```

- Finally, navigate terminal to project root and run sass to watch and compile:
```console
project\root\directory>sass --watch sass/style.scss:style.css --style nested
```
- Using the [`--style nested`](http://www.sass-lang.com/documentation/file.SASS_REFERENCE.html#output_style) command creates a stylesheet whose structure is easy to interpret.  Or we can compress the CSS output:
```console
>different command to watch and compress
```
- Compressing just before deploying to a live environment can be useful to trace **CSS** issues, especially larger projects.