The Text-as-Data website is hosted as a GitHub Page using [Jekyll](https://jekyllrb.com/). When you write a blog post, we recommend you to check it in your local environment. This instruction will explain how to run Jekyll locally on Mac, Linux (Ubuntu) and Windows computer. 

The steps are:

1. Install git
1. Install Ruby
1. Install Jekyll

(If you want to run a site written in Jekyll 2 and earlier, you also need to install [Node.js](https://nodejs.org/) and Python 2.7. However, Text-as-Data is written in Jekyll 3 so we skip them.)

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
If you keep your Mac OSX up-to-date (or you are using Yosemite or newer), you can use a version of Ruby comes with the OS. Some people prefer to keep the OS version of Ruby as is, and create an additional copy in a user folder. If you want to do so, probably the choice is to use [Homebrew](http://brew.sh/). 

# Linux (Ubuntu)

## 1.-2. Install All
You can just `apt-get` all requirements.
```
sudo apt-get install git ruby ruby-dev 
```

# Windows

For details see [Run Jekyll on Windows](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/).


## 1. Install git
Download and run [Git for Windows installer](https://git-for-windows.github.io/).

## 2. Install Ruby (and DevKit)
Install Ruby and DevKit from here: [http://rubyinstaller.org/downloads/](http://rubyinstaller.org/downloads/). 

Then in the shell window, run:
```
cd "RootDirectry of DevKit"
ruby dk.rb init
ruby dk.rb install
```

In order to use `watch` function (auto-update of a website as you modify) of Jekyll on Windows, you need to have a ruby gem called Windows Directory Monitor. To install, enter:
```
gem install wdm
```

# Install Jekyll
Once you get here, the only thing you need is to install a Jekyll gem. On a terminal window, enter the following:
```
gem install jekyll 
```
Text-as-Data website uses additional Jekyll packages. Install following packages:
```
gem install jekyll-feed
gem install jekyll-sitemap
```
Now the installation is complete. Let's check if your Jekyll is working.

# Test Jekyll
Here we clone a simple Jekyll theme and check you can launch it in your local environment. But before starting, if this is the first time for you to run a git command, you need to set up your git user.name and user.email. If don't have github account, please [create an account now](https://github.com/join?source=header) (it's free, you just need an email account). 

Now, enter the following on the console (`your_github_usetname` and `your.github@email.com` have to be replaced with actual info).
```
git config --global user.name "your_github_usetname"
git config --global user.email your.github@email.com
```

For testing, we are going to use a simple, right-weight Jekyll theme called [Arctic Fox Theme](https://github.com/diezcami/arctic-fox-theme/).

Open a terminal and `cd` in the directory you want to put the copy of repository, then type:
```
git clone https://github.com/diezcami/arctic-fox-theme/
```
Now you will have a folder named `arctic-fox-theme` in the current directly. Go into the directly and start Jekyll.
```
cd arctic-fox-theme
jekyll serve --baseurl ""
```
If Jekyll is working, you will see the following outputs on the console (this is an output from Mac OS):
```
Configuration file: /Users/*******/Desktop/temp/arctic-fox-theme/_config.yml
            Source: /Users/*******/Desktop/temp/arctic-fox-theme
       Destination: /Users/*******/Desktop/temp/arctic-fox-theme/_site
 Incremental build: disabled. Enable with --incremental
      Generating... 
                    done in 1.14 seconds.
 Auto-regeneration: enabled for '/Users/*******/Desktop/temp/arctic-fox-theme'
Configuration file: /Users/*******/Desktop/temp/arctic-fox-theme/_config.yml
    Server address: http://127.0.0.1:4000/
  Server running... press ctrl-c to stop.
```
Open your browser and access to [http://localhost:4000](http://localhost:4000). If you can see the page, the installation is successful.

