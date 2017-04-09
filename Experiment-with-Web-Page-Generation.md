## Preparation (1 week)

Do HTML Dog's [HTML Beginner Tutorial](http://htmldog.com/guides/html/beginner/).

Do HTML Dog's [CSS Beginner Tutorial](http://htmldog.com/guides/css/beginner/).

Read [the Wikipedia entry on Markdown](https://en.wikipedia.org/wiki/Markdown).

## Instructions (1 week)

__Write a Python script that transforms textual data in Markdown into a website.__ (1 week)

Your solution should avoid duplication of data and code.

Hints:

Install the Python-based markdown conversion library
[Python-Markdown](http://pythonhosted.org/Markdown/index.html).
I forked the original project to make one small modification:
I have the wikilinks extension use dashes instead of underscores.
I did this to better match the markdown supported by GitHub.
You can install the modified library as follows.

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

## Publish your website (1 week)

Publish your website so that it is accessible over the Internet.

You can optionally publish through [[Github Pages]].

