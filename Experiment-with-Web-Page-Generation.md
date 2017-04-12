## Preparation (1 week)

The code presented in this activity requires Python3.

Do HTML Dog's [HTML Beginner Tutorial](http://htmldog.com/guides/html/beginner/).

Do HTML Dog's [CSS Beginner Tutorial](http://htmldog.com/guides/css/beginner/).

Read [the Wikipedia entry on Markdown](https://en.wikipedia.org/wiki/Markdown).

## Instructions (1 week)

Complete an [[Experiment with Markdown]].

___
__Write a Python script that transforms textual data in Markdown into a website.__ (1 week)

Your solution should avoid duplication of data and code.
See one possible process described below.
___

## Publish your website (1 week)

Publish your website so that it is accessible over the Internet.

## One possible process

__DRAFT__

In this section, I will explain to you how I solved these problems.

Install the Python-based markdown conversion library [Python-Markdown](http://pythonhosted.org/Markdown/index.html)
into your Python3 environment.  To do this, I forked the original project to make one small modification:
I have the wikilinks extension use dashes instead of underscores.  I did this to better match the markdown supported by GitHub.  I used the following to install my fork of the library as follows.

~~~
git clone git@github.com:csusbdt/Python-Markdown.git
cd Python-Markdown
sudo python3 setup.py install
~~~

Test the library with the following.

```
import markdown

md = markdown.Markdown([
    "markdown.extensions.wikilinks(base_url=, end_url=.html)",
    "markdown.extensions.tables",
    "markdown.extensions.fenced_code"]
)

text = """
I'm a __bold__ word in the first paragraph.

I'm a [[Wiki Link]] in the second paragraph.

I'm an [External Link](https://github.com/csusbdt/cpas/wiki) in the third paragraph.
"""

html = md.convert(text)
print(html)
```

I plan on publishing my site through GitHub Pages, so I searched for and found [a stylesheet
that is designed to style HTML that was generated from GitHub-styled Markdown](https://github.com/sindresorhus/github-markdown-css).  The following shows how to import the stylesheet into your HTML file.

~~~
<link rel="stylesheet" href="github-markdown.css">
~~~

[Here is the script](https://github.com/csusbdt/cpas/blob/master/wiki.py) that I wrote to generate HTML from code
from a directory with markdown files (ending with *.md).

More explanation to come ...