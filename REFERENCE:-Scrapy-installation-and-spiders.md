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
FILES_STORE = "./output"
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
Now we will write the python code that actually tells our spider what to do. Create a new file in acadiaspider/spiders called dezeenspider.py and open it up. 

```python
# -*- coding: utf-8 -*-
from acadiascraper.items import *
import scrapy
 
class DezeenSpider(scrapy.Spider):
	name = "dezeen-spider"
	def start_requests(self):
		#Specify the start and end pages of your scrape (0,10) will scrape from page 0 through to page 10 (0,1000) will scrape from page 0 through to page 1000 etc
		for page in range(0,10):
			yield self.make_requests_from_url('https://www.dezeen.com/page/%d'%page)
	
	def parse(self, response):
		for href in response.xpath("//ul[contains(@class, 'main-story-list')]//h3//a"):
		# get all of the projects on the page based on the markup
			if href is not None:
				#print href
				urlpath = response.urljoin(href.xpath("@href").extract_first())
				#print urlpath
				#call the parse_project function
				yield scrapy.Request(urlpath, self.parse_project)
		
		# Alternatively, if your site doesnt support page numbers in the url, 
		# you can extract the 'Next' link from the pagination, load it and parse it
		#next = response.css("div.pagination").xpath("a[contains(., 'next')]")
		#if next is not None:
			#yield scrapy.Request(next.xpath("@href").extract_first(), self.parse)

	def parse_project(self, response):
		#Lets try to grab some images. We can even check to markup to only get certain
		# types of images. Here we can check if image is a drawing
		#img = response.xpath("//img[contains(@alt, 'elevation') or contains(@alt, 'Elevation') or contains(@alt, 'plan') or contains(@alt, 'Plan') or contains(@alt, 'section') or contains(@alt, 'Section')]/@src").extract()
		
		# get the image path to the nr image - ie. the main one
		img = response.xpath('//img[contains(@class, "size-full")]/@src').extract()
		imgURL = img #[i.split("?")[0] for i in img]
		
		#print imgURL
		
		# grab the title and publication date of the current issue
		title = ' '.join(s.rstrip().lstrip() for s in response.css("article.main-article h1::text").extract())
		tags = response.css(".article-tags a::text").extract()
 		body = ' '.join(s.rstrip() for s in response.css("section.main-article-body p::text").extract() if len(s.rstrip())>0)
		#print body
		#Check if we got any images. 
		#uncomment the line bellow to only yield projects that have certain tags eg. wood
		if imgURL is not None and ("wood" in tags):
		#if imageURL is not None:
			yield AcadiascraperItem(title=title, tags=tags, body=body, file_urls=imgURL)
```

You might need to change the line endings to unix by going to Edit > EOL Conversion > Unix. 

I'll walk through this code one step at a time. First we are make sure we are working with the right encoding and import all of the libraries we will need.

```python
# -*- coding: utf-8 -*-
from acadiascraper.items import *
import scrapy
```

Then we define our spider class and implement the start_requests method that is called by the spider on initialisation. This spider is going to crawl pages from dezeen - but you can use the exact same structure to crawl any paginated website.

```python
class DezeenSpider(scrapy.Spider):
	name = "dezeen-spider"
	def start_requests(self):
		#Specify the start and end pages of your scrape (0,10) will scrape from page 0 through to page 10 (0,1000) will scrape from page 0 through to page 1000 etc
		for page in range(0,10):
			yield self.make_requests_from_url('https://www.dezeen.com/page/%d'%page)
```

The parse method gets called once per page in our start pages. You can also run this recursively to scrape pages with 'next' buttons etc. 

```python
def parse(self, response):
		for href in response.xpath("//ul[contains(@class, 'main-story-list')]//h3//a"):
		# get all of the projects on the page based on the markup
			if href is not None:
				#print href
				urlpath = response.urljoin(href.xpath("@href").extract_first())
				#print urlpath
				#call the parse_project function
				yield scrapy.Request(urlpath, self.parse_project)
```

We define the parse_project method to tell our spider what to scrape. 
```python
def parse_project(self, response):
		#Lets try to grab some images. We can even check to markup to only get certain
		# types of images. Here we can check if image is a drawing
		#img = response.xpath("//img[contains(@alt, 'elevation') or contains(@alt, 'Elevation') or contains(@alt, 'plan') or contains(@alt, 'Plan') or contains(@alt, 'section') or contains(@alt, 'Section')]/@src").extract()
		
		# get the image path to the nr image - ie. the main one
		img = response.xpath('//img[contains(@class, "size-full")]/@src').extract()
		imgURL = img #[i.split("?")[0] for i in img]
		
		#print imgURL
		
		# grab the title and publication date of the current issue
		title = ' '.join(s.rstrip().lstrip() for s in response.css("article.main-article h1::text").extract())
		tags = response.css(".article-tags a::text").extract()
 		body = ' '.join(s.rstrip() for s in response.css("section.main-article-body p::text").extract() if len(s.rstrip())>0)
		#print body
		#Check if we got any images. 
		#uncomment the line bellow to only yield projects that have certain tags eg. wood
		if imgURL is not None and ("wood" in tags):
		#if imageURL is not None:
			yield AcadiascraperItem(title=title, tags=tags, body=body, file_urls=imgURL)
```
## Running the spider 

Open a new terminal and navigate to the acadiascraper folder. Then run the following command. 

```bash
cd acadia/acadiascraper
scrapy crawl dezeen-spider -o output.json
```

The spider will save any images it find to the output directory we specified in settings.py, and will create a json file with all of our data. 

## (optional) Different Acadia Spiders

Note - Archdaily implemented scraping protection after we downloaded so many of their images. If you want to scrape archdaily you will need to downgrade the version of cryptography you are using at risk of breaking other code. 

```bash
sudo pip install --upgrade ‘cryptography<2’
```

We have written several spiders that scrape both archdaily and dezeen. You can use them by calling the following names after the crawl function:<br></br>
dezeen-spider<br></br>
ad-projects<br></br>
ad-categories<br></br>
ad-tags<br></br>