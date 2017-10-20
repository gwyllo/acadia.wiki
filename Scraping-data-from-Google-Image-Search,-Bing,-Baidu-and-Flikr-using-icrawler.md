## Introduction
Documentation: http://icrawler.readthedocs.io/

This package is a mini framework of web crawlers. With modularization design, it can be extended conveniently. It supports media data like images and videos very well, and can also be applied to texts and other type of files. Scrapy is heavy and powerful, while icrawler is tiny and flexible.

With this package, you can write a multiple thread crawler easily by focusing on the contents you want to crawl, avoiding some troublesome problems like exception handling, thread scheduling and communication.

It also provides built-in crawlers for popular image sites like flickr and search engines such as Google, Bing and Baidu. If you want to add your own crawlers into built-in, welcome for pull requests.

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

## Use