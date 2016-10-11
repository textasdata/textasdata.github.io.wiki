In order to create a new post, the only thing you need to do is to create a markdown file in `_posts` folder. There is a template file in the `miscellaneous` folder. Copy the template file into `_post`, change the filename as you like then start editing. In the current configuration of our blog, the filename does not affect the setting of your post, but we recommend to stick to the format of `yyyy-mm-dd-post_title.md`.

## Edit YAML front matter
Post files consist of two sections: the **YAML front matter** and **body**. The YAML front matter looks like this.
```
---
title: Your Post Title
date: 0000-01-01
author: Your Name
layout: post
permalink: /0000/01/post_template/
tags:
  - Uncategorized
---
```
Replace the value of each field appropriately.
`title` field indicates the blog post title, and `author` should be your name. Tags can have multiple values and the format should be like:
```
tags:
  - General
  - quanteda
  - R
```
Text-as-data blog team can fill in other fields later, but we appreciate if you can supply information on `date` and `permalink` as well. Please do not change the value of `layout` field. 

## Edit the body of your post
Any texts after the YAML front matter become the body of your post. The markdown language is [Github-flavored Markdown](https://help.github.com/categories/writing-on-github/). A quick reference to the markdown is found [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


For syntax highlighing of `R`, use the following format:
<pre lang="no-highlight"><code>
```r
library(quanteda)
kwic(uk2010immigCorpus, "deport", 3)
```
</code></pre>
This will produce:
```r
library(quanteda)
kwic(uk2010immigCorpus, "deport", 3)
```

## Check your writing

We recommend checking your writing on a web browser while composing the post. There are two ways to do it. 

### Check your writing on your GitHub Pages
If you upload your updates to your forked repository, the updates are automatically integrated into your GitHub Pages. You can do this by `commit` and `push` function of `git`.

If you are using a console to use git, here is the steps (make sure that your `user.name` and `user.email` are [appropriately configured](https://help.github.com/articles/setting-your-username-in-git/), use your GitHub name for `user.name`)

1. Save all changes
1. Commit your changes by entering 

         git commit -a -m "Write some message about the content of change"

1. Push the commit (i.e. upload the changes)

         git push origin master

1. Wait for your GitHub Pages regenerated (it usually takes less than a minute)
1. Go to the GitHub Pages on your browser and check the updates

If you are using GitHub Desktop app, `commit` and `push` can be done in the app.

### Check your writing locally
You may find it convenient if you can check your post on your browser as you edit. By installing a Jekyll server on your computer, you can. The installation instruction is found [here](https://github.com/textasdata/textasdata.github.io/wiki/Set-up-a-Local-Jekyll-Environment-(optional)).

In order to start the Jekyll server and check your writing:

1. Open Terminal
1. Go to the root directory of `textasdata.github.io` using `cd`
1. Enter `jekyll serve --baseurl ""`
1. Go to the URL `http://127.0.0.1:4000/` in your browser
1. Find your post on the top page and click READ MORE

By default, Jekyll server is running on a "watch" mode, which means that the pages are regenerated in real time while editing and by refreshing your browser you can see the updates.

Once you finish writing and checking, you can now [submit a post](https://github.com/textasdata/textasdata.github.io/wiki/Submit-your-post).

