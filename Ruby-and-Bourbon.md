Helpful links
> [Ruby Installer for Windows](http://rubyinstaller.org/)
> [Bundler](http://bundler.io/): The best way to manage a Ruby application's gems  
> [DevKit for Windows](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/)

- If Ruby is not installed on your system, download and install from [here](http://rubyinstaller.org/):  
  Select Language > accept license > tick box beside Add Ruby executables to your PATH > Install > Finish
- Installing DevKit for Windows isn't absolutely necessary, but [suggested](https://corlewsolutions.com/articles/article-22-install-ruby-devkit-on-windows-7).  The link above outlines the installation process.  
- Once Ruby is installed, open your command line terminal:
```console
>ruby -v
ruby 2.3.3p222 (2016-11-21 revision 56859) [x64-mingw32]        ## indicates installed

>gem install rubygems-update                                    ## install rubygems-update
Fetching: rubygems-update-2.6.8.gem (100%)
Successfully installed rubygems-update-2.6.8
Parsing documentation for rubygems-update-2.6.8
Installing ri documentation for rubygems-update-2.6.8
Done installing documentation for rubygems-update after 38 seconds
1 gem installed
                                 
>gem update                                                     ## updates gems installed with Ruby
```
- Next, install Sass, Bourbon, Bitters and Neat:
```console
>>gem install sass
Successfully installed sass-3.4.23
Parsing documentation for sass-3.4.23
Done installing documentation for sass after 4 seconds
1 gem installed

>gem install bourbon
Fetching: thor-0.19.4.gem (100%)
Successfully installed thor-0.19.4
Fetching: bourbon-4.2.7.gem (100%)
Successfully installed bourbon-4.2.7
Parsing documentation for thor-0.19.4
Installing ri documentation for thor-0.19.4
Parsing documentation for bourbon-4.2.7
Installing ri documentation for bourbon-4.2.7
Done installing documentation for thor, bourbon after 2 seconds
2 gems installed

>gem install bitters
Fetching: bourbon-5.0.0.beta.7.gem (100%)
Successfully installed bourbon-5.0.0.beta.7
Fetching: bitters-1.5.0.gem (100%)
Successfully installed bitters-1.5.0
Parsing documentation for bourbon-5.0.0.beta.7
Installing ri documentation for bourbon-5.0.0.beta.7
Parsing documentation for bitters-1.5.0
Installing ri documentation for bitters-1.5.0
Done installing documentation for bourbon, bitters after 0 seconds
2 gems installed

>gem install neat
Fetching: neat-1.8.0.gem (100%)
Successfully installed neat-1.8.0
Parsing documentation for neat-1.8.0
Installing ri documentation for neat-1.8.0
Done installing documentation for neat after 0 seconds
1 gem installed

>                              
```