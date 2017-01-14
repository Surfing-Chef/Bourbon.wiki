- Check if **Node.js** is installed:
```console
>npm -v            
3.10.9           ## installed version of NPM will show if Node.js is installed                                  
```

- Check for global updates.  Always worth the time to update your workflow before starting a new project:
```console
## NPM ##
>npm update -g npm                 ## node-package-manager
>npm list -g --depth=0             ## simple list of globally installed packages
>npm install -g npm-check          ## installs a package update checker
>npm-check -g                      ## shows npm packages requiring updates
>npm-check -gu                     ## shows npm packages requiring updates with interative options to update
```
- Installing Gulp globally is required before project specific installs and package.json dependencies:
```console
>npm install -g gulp               
```  
