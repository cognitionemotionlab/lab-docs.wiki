# Getting Started
Edits to the lab Wiki are restricted to lab members

For brand new users, follow these steps to get started:
1. Make a [GitHub account](https://github.com/join)
2. Email Justin (justin.r.keene@ttu.edu) asking for contributor access. Be sure to include your GitHub user name
3. There are two ways to edit the Wiki:
	* Using GitHub's online WYSIWYG editor
	* Cloning the markdown files on your local system and editing them locally (there are two ways to do this, as noted below. Pick the one that works the easiest for you so that there aren't any barriers to your desire to add to the wiki.)

To clone the lab wiki, enter this command in a terminal
NOTE: This assumes:
* You already have Git installed on your local machine
* You are working in the directory where you would like to clone the lab wiki (e.g., your home directory)
* You have already set up [SSH keys for your GitHub account](https://help.github.com/articles/connecting-to-github-with-ssh/)


```bash
$ git clone git@github.com:https://github.com/cognitionemotionlab/lab-docs.wiki.git
```

You can also edit, commit, and push any changes to the Wiki via [RStudio](https://www.rstudio.com/) by following [these directions](http://happygitwithr.com/index.html).

# Quick Tips
GitHub uses a [special flavor of markdown](https://help.github.com/categories/writing-on-github/). It is easy to use, but 
[here is a great guide](https://guides.github.com/features/mastering-markdown/) with examples of most everything you will 
need.

If you want to link to a specific Wiki page, this is easy. Just type `[[This Page Title]]`. This will link you to a page with "This Page Title".

If you figure out how to do something cool, please add it (and the relevant GitHub repo and notebooks) to the Wiki!
