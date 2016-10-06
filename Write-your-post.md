In order to create a new post, the only thing you need to do is to create a markdown file in `_posts` folder. There is a template file in the `miscellaneous` folder. Copy the file into `_post`, change the filename as you like then start editing. In the current configuration of our blog, the filename does not affect the setting of your post, but we recommend to stick to the format of `yyyy-mm-dd-post_title.md`.

## Edit YAML front matter
Post files consist of two sections the _YAML front matter_ and _body_. The YAML front matter looks like this.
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

`title` field indicates the blog post title, and `author` should be your name. Tags can have multiple values the format should be like:
```
tags:
  - General
  - quanteda
  - R
```
We can edit other fields later, but we appreciate if you can supply information on `date` and `permalink`.
Please do not change the value of `layout` field. 

## Edit the body of your post
Any texts after the YAML front matter become the body of your post. The markdown language is [Github-flavored Markdown](https://help.github.com/categories/writing-on-github/). A quick reference to the markdown is [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


For syntax highlighing of `R`, use the following syntax:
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

### Check your writing on your GitHub Pages
Once you finish the 

You can do this by `commit` and `push` function of `git`.



### Check your writing locally
You may find it convenient if you can check your post on your browser as you edit. By installing a Jekyll server on your computer, you can. The installation instruction is found [here](https://github.com/textasdata/textasdata.github.io/wiki/Set-up-a-Local-Jekyll-Environment-(optional)).

In order to start the Jekyll server and check your writing

1. Open Terminal
1. Go to the root directory of `textasdata.github.io` using `cd`
1. Enter `jekyll serve --baseurl ""`
1. Go to the URL `http://127.0.0.1:4000/`
1. Find your post and click READ MORE

The pages are updated in real time and by refreshing your browser you can see the updates.



