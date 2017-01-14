- Check if **Node**, **NPM** and **Ruby** are installed:
```console
>npm -v            ## Version of NPM will show if Node.js is installed.
3.10.9                           

>ruby -v
ruby 2.3.3p222 (2016-11-21 revision 56859) [x64-mingw32]
```

- Check for global updates.  Always worth the time to update your workflow before starting a new project:
```console
## NPM ##
>npm update -g npm          ## node-package-manager
>npm list -g --depth=0      ## simple list of globally installed packages
>npm install -g npm-check   ## installs a package update checker
>npm-check -g               ## shows npm packages requiring updates
>npm-check -gu              ## shows npm packages requiring updates with interative options to update

## Ruby ##
>gem update --system        ## check Ruby is up to date
>gem list                   ## list locally installed gems
>gem outdated               ## list locally installed gems with newer versions
>gem update GEMNAME --pre   ## updates installed gem with newest version
```
- Download and install [Node.js](https://nodejs.org/en/) and/or [Ruby](https://rubyinstaller.org/) if necessary. 