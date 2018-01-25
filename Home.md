Welcome to the note wiki!
123 20180125
Simplest scraping¶
We gonna show how to open a very simple webpage, and read all the content in it.

In [1]:
from urllib.request import urlopen

# if has Chinese, apply decode()
html = urlopen("https://morvanzhou.github.io/static/scraping/basic-structure.html").read().decode('utf-8')
print(html)