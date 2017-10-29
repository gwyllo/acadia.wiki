## icrawler 
The following will install icrawler on a linux machine from scratch. Note that most of these instructions are from the [original documentation](http://icrawler.readthedocs.io/) If you are using our ACADIA ML Image you can skip these steps: icrawler is already installed for you.

This package is a mini framework of web crawlers. Scrapy is heavy and powerful, while icrawler is tiny and flexible. icrawler is useful because it provides built-in crawlers for popular image sites like flickr and search engines such as Google, Bing and Baidu.

### Installation
The quick way:
`pip install icrawler`

You can also manually install it by:
```bash
git clone git@github.com:hellock/icrawler.git
cd icrawler
sudo python setup.py install
```
## Using
Note - I'm using Notepad++ FTP to edit files since it is quicker than the paperspace remote desktop. If you want to setup Notepad++ FTP you can do so [here](https://github.com/gwyllo/acadia/wiki/Getting-Started-with-Paperspace,-winSCP-and-Notepad--)

To use icrawler you will need to navigate to the ml/icrawler/acadia_spiders directory within the paper space terminal

### Google
Before we enter any commands into the terminal we must first edit the google_crawler.py file located in the directory ml/icrawler/acadia_spiders. Using notepad++ FTP to edit the file - specify the google search keyword as well as the maximum amount of images you want to scrape. For this example we are going to search for 'morphosis plan' with a maximum number of '1000' search results. 

```bash
from icrawler.builtin import BaiduImageCrawler, BingImageCrawler, GoogleImageCrawler

google_crawler = GoogleImageCrawler(parser_threads=2, downloader_threads=4,
	storage={'root_dir': 'your_image_dir'})
google_crawler.crawl(keyword='brick building', offset=0, max_num=1000,
	date_min=None, date_max=None,
	min_size=(200,200), max_size=None)
```
ctrl+s the file and in the terminal run the command:

`python google_crawler.py`

icrawler will now go through and scrape the original images from the first 1000 results of the specified google search and will save them numerically in the icrawler dir in a folder called your_image_dir

### Bing & Baidu
The process is the exact same for both the bing & baidu crawlers just subtitute the file: `python google_crawler.py`

for `python bing_crawler.py` or `python baidu_crawler.py`