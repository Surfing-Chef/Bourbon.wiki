- Check **Ruby** is installed:
```console
>ruby -v
ruby 2.3.3p222 (2016-11-21 revision 56859) [x64-mingw32]
```
- Check for global updates.  Always worth the time to update your workflow before starting a new project:
```console
## Ruby ##
>gem update --system        ## check Ruby is up to date
>gem list                   ## list locally installed gems
>gem outdated               ## list locally installed gems with newer versions
>gem update GEMNAME --pre   ## updates installed gem with newest version
```
