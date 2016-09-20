The Text-as-Data website is hosted as a GitHub Page using [Jekyll](https://jekyllrb.com/). When you write a blog post, we recommend you to check it on your post in your local environment. This instruction will give you to do it for Mac, Linux (Ubuntu) and Windows. 

The steps are:

1. Install git
1. Install Ruby
1. Install Jekyll

(If you want to run a site written in Jekyll 2 and earlier, you also need to install [Node.js](https://nodejs.org/) and Python 2.7. However, Text-as-Data is written in Jekyll 3 so we skip them)

# Mac

## 1. Install `git`
If you do not have a git environment, the first thing is to install `git`. In order to check whether you have already installed git, type:
```
git --version
```
on the console. It the output says something like:
```
git version 1.9.3 (Apple Git-50)
```
Then you are good to go.

In Mac, the easiest way to install git is to install Xcode Command Line Tools (CLT). First, download and install Xcode from the App Store ([Link](https://itunes.apple.com/us/app/xcode/id497799835?mt=12)), then in the terminal window, type:
```
xcode-select --install
```

## 2. Install Ruby
If you keep your Mac OSX up-to-date (or you are using Yosemite or newer), you can use a version of Ruby comes with the OS. Some people prefer to keep the OS version of Ruby as is, and create an additional copy in a user folder. If you want, probably the choice is to use [Homebrew](http://brew.sh/). 

# Linux (Ubuntu)

## 1.-3. Install All
You can just `apt-get` all requirements.
```
sudo apt-get install git ruby ruby-dev make gcc 
```

# Windows

For details see [Run Jekyll on Windows](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/)


## 1. Install git
Download and run [Git for Windows installer](https://git-for-windows.github.io/).

## 2. Install Ruby (and DevKit)
Install Ruby and DevKit from here: [http://rubyinstaller.org/downloads/](http://rubyinstaller.org/downloads/). Then in the shell window, run:
```
cd "RootDirectry of DevKit"
ruby dk.rb init
ruby dk.rb install
```

# Install Jekyll
Once you get here, the only thing you need is to install a Jekyll gem. On a terminal window, enter the following:
```
gem install jekyll 
```
Text-as-Data website uses additional Jekyll packages. Install there packages:
```
gem install jekyll-feed
gem install jekyll-sitemap
```
Now the installation is complete. Let's test your Jekyll is working.


