This tutorial explains what to do before writing your post.

## Create a GitHub account
Create a GitHub account from [here](https://github.com/join?source=header-home) if you don't have one. Also, if you want to minimize your work on the console (and if you are a Mac/Windows user), we'd recommend you to download [Github Desktop](https://desktop.github.com/), which is one of desktop clients for Github.

If you are new to GitHub and have never used `git`, you may have to install a git environment. Go to a page on [Setup Jekyll](https://github.com/textasdata/textasdata.github.io/wiki/Set-up-a-Jekyll-environment-locally-(optional)) of this wiki and install a git environment if necessary.

## Fork the repository

1. Log in your GitHub account
1. Fork the repository
    1. Go to [https://github.com/textasdata/textasdata.github.io/](https://github.com/textasdata/textasdata.github.io/). 
    1. Click `Fork` button

Now you can see the forked repository on your GitHub page. 

### Publish the page
Next step is to publish the blog for testing purposes. By publishing the blog, you can check your blog post on your browser. The process is as follows 

1. Go to the forked repository page (which is usually `https://github.com/your_github_name/textasdata.github.io/`)
1. Click "Settings", scroll down to "GitHub Pages"
1. Select "master branch" and click "Save"

Now you will see a message saying "Your site is published at [https://your_github_name.github.io/textasdata.github.io/](https://your_github_name.github.io/textasdata.github.io/)". Click the URL to see if the page exists.



## Clone the repository in your computer

You will clone a repository in your computer (i.e. create a local copy of the repository) and work on it. To create a clone, go to the page of forked repository (_not the original on github.com/textasdata_), and click `Clone or download`. 

### If you don't have "Github Desktop"
Copy the https link at `Clone with HTTPS`, then open your console, change the current directory to the directory where you want to place the clone, then enter (you just type `git clone` and paste the url):
```
git clone https://github.com/your_github_name/textasdata.github.io.git
```

### If you do have "Github Desktop"
Click "Open in Desktop" and follow the instruction. 

Now you are ready to [write a post](https://github.com/textasdata/textasdata.github.io/wiki/Write-your-post)
