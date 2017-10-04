## Scrapy Install
The following will install scrapy on a linux machine from scratch. Note that most of these instructions are a simplified version of this tutorial [Time Cover Spider](https://www.pyimagesearch.com/2015/10/12/scraping-images-with-python-and-scrapy/). If you are using our ACADIA ML Image you can skip these steps: scrapy is already installed for you. 

First, install a few dependencies for parsing HTML

```bash
sudo apt-get install libffi-dev
sudo apt-get install libssl-dev
sudo apt-get install libxml2-dev libxslt1-dev
```

Then install pillow and scrapy, and on paperspace make sure everything is up to day. 

```bash
sudo pip install pillow
sudo pip install scrapy
sudo pip install --upgrade scrapy
sudo pip install --upgrade twisted
sudo pip install --upgrade pyopenssl
```

## Creating a new scrapy spider

Once Scrapy is installed and running you can run the startproject command to set up a directory structure (~/acadiascraper) and default settings for your spider. Lets call this acadiascraper. After this command you can exit the terminal - it is easier to work in an editor to write python code. 

```bash
scrapy startproject acadiascraper
```

## Modifying the acadiascraper project settings 

Note - I'm using Notepad++ FTP to edit files since it is quicker than the paperspace remote desktop. If you want to setup Notepad++ FTP you can do so [here](https://github.com/gwyllo/acadia/wiki/Getting-Started-with-Paperspace,-winSCP-and-Notepad--)

Navigate to your ~/acadiascraper/settings.py file and open it. Find the ITEM_PIPELINES setting and uncomment it to change it to 

```python
ITEM_PIPELINES = {
#	'acadiascraper.pipelines.AcadiascraperPipeline': 300,
	'scrapy.contrib.pipeline.images.FilesPipeline': 1,
}
```

Then go ahead and change the directory where scrapy will save files to by adding the following to the end of settings.py file. We will also change the default encoding to make it slightly easier to scrape rich text. Once you've made these changes hit Ctrl+S to save the file and upload it to our paperspace instance.

```python
FILES_STORE = "/home/paperspace/acadiaspider/output"
FEED_EXPORT_ENCODING = 'utf-8'
```

## Creating a Spider

Now we will edit items.py to define all of the fields we intend to scrape. All we are doing here is getting scrapy to build a dictionary that it will later populate with all of the data returned by the spiders. You can modify the names of these items (or add more) to whatever makes sense for your project. 

Here is a pretty thorough template for our ACADIA bots. Save and upload this when you're done.

```python 
import scrapy
class AcadiascraperItem(scrapy.Item):
	title = scrapy.Field()
	tags = scrapy.Field()
	body = scrapy.Field()
	file_urls = scrapy.Field()
	files = scrapy.Field()
```

Now we will write the python code that actually tells our spider what to do. Create a new file in acadiaspider/spiders called acadiaspider.py and open it up.

I'll walk through this code one step at a time. First we are going to make sure we are working with the right encoding and import all of the libraries we will need.

```python
# import the necessary packages
# -*- coding: utf-8 -*-
from timecoverspider.items import *
import scrapy
```

Then we will define our spider class and implement the start_requests method that is called by the spider on initialisation. This spider is going to crawl pages from archdaily - but you can use the exact same structure to crawl any paginated website. 

```python
class AcadiaSpider(scrapy.Spider):
	#we will use the name of the spider to run our program
	name = "archdaily-spider"
	def start_requests(self):
		#iterate over pages to scrape
		for page in range(0,1):
			yield self.make_requests_from_url('http://www.archdaily.com/projects/page/%d'%page)
	#an alternative to start_requests is to define start_urls
	#start_urls = ["http://www.archdaily.com/projects/page/1","http://www.archdaily.com/projects/page/2","http://www.archdaily.com/projects/page/3"]
```
