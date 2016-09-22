This tutorial explains how to contribute to our blog through an easiest method.

## 0. Create a github account
Create a github account from [here](https://github.com/join?source=header-home) if you don't have one. Also, if you want to minimize your work on console (and if you are a Mac/Windows user), we'd recommend you to download from [Github Desktop](https://desktop.github.com/).

If you are new to github and don't want to use Github Desktop, you may have to install a git environment. Go to [Setup Jekyll](https://github.com/textasdata/textasdata.github.io/wiki/Install-Jekyll) of this wiki and install a git environment if necessary.


## 1. Fork the repository

1. Log in your github account
1. Fork the repository
    1. Go to [https://github.com/textasdata/textasdata.github.io/](https://github.com/textasdata/textasdata.github.io/). 
    1. Click `Fork` button

Now you can see the forked repository on your github page. 

## 2. Clone the repository, create your brunch, and publish it

You will create a copy of cloned repository in your computer and work on it. The first is cloning it. First, go to the page of cloned repository (not the original), and click `Clone or download`. 

### 2.1 If you don't have "Github Desktop"
Copy the https link at `Clone with HTTPS`, then open your console, change the current directory to the directory to place the clone, then enter (you just type `git clone` and :
```
git clone https://github.com/your_github_name/textasdata.github.io.git
```


### 2.2 If you do have "Github Desktop"
Click "Open in Desktop" and follow the instruction. Now you can go 2.3.

### 2.3 Publish the page
First you need to edit a Jekyll config file. Find the following line in the `_config.yml` on your local clone,
```
baseurl: ""
```
and change the line to 
```
baseurl: "/textasdata.github.io"
```

You now need to update the remote repository on the github by entering following:
```
git commit --all -m "updated _config.yml"
git push
```
You can do the same on Github Desktop pretty easily.

Let's publish the page so that you can see your writing on your web browser. 

Now, you will be able to access a github page generated from the forked repository at [https://your_github_name.github.io/textasdata.github.io](https://your_github_name.github.io/textasdata.github.io).

## 4. Write your post

## 5. Check your post on your github page


## 6. Create a new branch and send a pull request
