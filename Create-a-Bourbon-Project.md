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

- Append the following **SCSS** to the **styles.scss** file in root of the **sass** folder - or copy and paste from [here](https://gist.github.com/Surfing-Chef/d829975e9411e6c121ce30ddab7e30d2), replacing the the entire content:
```css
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