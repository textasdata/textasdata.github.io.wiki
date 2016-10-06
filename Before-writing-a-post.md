This tutorial explains what to do before writing your post.

## 0. Create a GitHub account
Create a GitHub account from [here](https://github.com/join?source=header-home) if you don't have one. Also, if you want to minimize your work on the console (and if you are a Mac/Windows user), we'd recommend you to download from [Github Desktop](https://desktop.github.com/).

If you are new to GitHub and have never used `git`, you may have to install a git environment. Go to [Setup Jekyll](https://github.com/textasdata/textasdata.github.io/wiki/Install-Jekyll) of this wiki and install a git environment if necessary.


## 1. Fork the repository

1. Log in your GitHub account
1. Fork the repository
    1. Go to [https://github.com/textasdata/textasdata.github.io/](https://github.com/textasdata/textasdata.github.io/). 
    1. Click `Fork` button

Now you can see the forked repository on your GitHub page. 


## 2. Clone the repository in your local folder

You will create a copy of cloned repository in your computer and work on it. The first is cloning it. First, go to the page of cloned repository (not the original), and click `Clone or download`. 

### 2.1 If you don't have "Github Desktop"
Copy the https link at `Clone with HTTPS`, then open your console, change the current directory to the directory to place the clone, then enter (you just type `git clone` and :
```
git clone https://github.com/your_github_name/textasdata.github.io.git
```

### 2.2 If you do have "Github Desktop"
Click "Open in Desktop" and follow the instruction. 

## 3 Create your branch and publish the page

The contribution to our blog will be made as a *pull request*. For that purpose you need to:

1. create your local branch and write a post in it
2. send a pull request to reflect your change to our blog

This section explain 1.
### 3.1 Create a branch
If you are not using GitHub Desktop, followings are steps to create your branch:

1. Open Terminal
1. Go to the root directory of `textasdata.github.io` using `cd`
1. Create new branch by typing

          git checkout -b your_branch_name

   `your_branch_name` is arbitrary.
1. ***

### 3.2 Publish the page
Next step is to publish the blog for testing purposes. By publishing the blog, you can check your blog post on your browser. The process is as follows 

1. Go to the forked repository page (which is usually `https://github.com/your_github_name/textasdata.github.io/`)
1. Click "Settings", scroll down to "GitHub Pages"
1. Select "master branch" and click "Save"
Now you will see a message saying "Your site is published at [https://your_github_name.github.io/textasdata.github.io/](https://your_github_name.github.io/textasdata.github.io/)". Click the URL to see if the page exists.

