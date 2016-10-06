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

