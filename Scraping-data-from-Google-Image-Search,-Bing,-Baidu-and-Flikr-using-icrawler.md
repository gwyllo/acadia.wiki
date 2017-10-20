## Introduction
Documentation: http://icrawler.readthedocs.io/

This package is a mini framework of web crawlers. Scrapy is heavy and powerful, while icrawler is tiny and flexible.

icrawler is useful because it provides built-in crawlers for popular image sites like flickr and search engines such as Google, Bing and Baidu.

## Requirements & Installation
Python 2.7+ or 3.4+ (recommended). 

### Installation
The quick way:
`pip install icrawler`

You can also manually install it by:
```bash
git clone git@github.com:hellock/icrawler.git
cd icrawler
sudo python setup.py install
```
If you are using our ACADIA ML Image you can skip these steps: icrawler is already installed for you.

## Examples


### Google
open `google_crawler.py` using notepad++

Now you need to specify the google search keyword as well as the maximum amount of images you want to scrape. To do this edit the .py file with the relevant information. For this example we are going to search for morphosis plan with a maximum number of 1000 search results. 

`google_crawler.crawl(keyword='morphosis plan', max_num=1000`

ctrl+s the file and in the terminal run

`python google_crawler.py`

icrawler will now go through and scrape the original images from the first 1000 results of the specified google search and will save them numerically in the icrawler dir in a folder called your_image_dir
