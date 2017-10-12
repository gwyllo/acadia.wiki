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
FILES_STORE = "/home/paperspace/acadiascraper/output"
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

Now we will write the python code that actually tells our spider what to do. Create a new file in acadiaspider/spiders called acadiaspider.py and open it up. (TODO: NOT SURE IF THIS IS AN ISSUE OR NOT BUT IT IS PROBABLY WORTH EXPLAINING THAT THE FOLLOWING CODE IS SPECIFICALLY FOR ARCH DAILY, IT MIGHT TAKE A WHILE FOR THE STUDENTS TO READ THE SCRAPY DOCS AND UNDERSTAND THAT CERTAIN SYNTAX IS RELATED SPECIFICALLY TO ARCH DAILYS HTML AND THIS WILL CHANGE DEPENDING ON THE WEBSITE THEY WANT TO SCRAPE (SEE DEVTOOLS TUTORIAL BELOW))

```python
# -*- coding: utf-8 -*-
from acadiascraper.items import *
import scrapy
 
class ArchdailySpider(scrapy.Spider):
	name = "archdaily-spider"
	def start_requests(self):
		for page in range(0,10):
			yield self.make_requests_from_url('http://www.archdaily.com/projects/page/%d'%page)
	#start_urls = ["http://www.archdaily.com/projects/page/1","http://www.archdaily.com/projects/page/2","http://www.archdaily.com/projects/page/3"]
	
	def parse(self, response):
		# get all of the projects on the page based on the markup
		for href in response.xpath("//div[contains(@class, 'afd-post-stream')]/h3/a"):
			if href is not None:
				urlpath = response.urljoin(href.xpath("@href").extract_first())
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
		img = response.xpath("//img[contains(@alt, 'elevation') or contains(@alt, 'Elevation') or contains(@alt, 'plan') or contains(@alt, 'Plan') or contains(@alt, 'section') or contains(@alt, 'Section')]/@data-src").extract()
		#photographs are identified with the © symbol
		#img = response.xpath(u"//img[contains(@alt, '©')]/@data-src").extract()
		#all images
		#img = response.xpath("//img/@data-src").extract()
		#store the result 
		imageURL = [response.urljoin(i) for i in img]
		
		# grab the title and publication date of the current issue
		title = ' '.join(s.rstrip().lstrip() for s in response.css("header.article-header h1::text").extract())
		tags = response.css(".single-tags-cats a::text").extract()
 		body = ' '.join(s.rstrip() for s in response.css(".afd-post-content p::text").extract() if len(s.rstrip())>0)
		
		# Check if we got any images. One way of parsing the scrape is to only 
		# yield projects that have certain tags e.g. 
		# if imgURL is not None and ("Houses" in tags):
		if imageURL is not None:
			yield AcadiascraperItem(title=title, tags=tags, body = body, file_urls=imageURL)
```

You might need to change the line endings to unix by going to Edit > EOL Conversion > Unix. 

I'll walk through this code one step at a time. First we are make sure we are working with the right encoding and import all of the libraries we will need.

Then we define our spider class and implement the start_requests method that is called by the spider on initialisation. This spider is going to crawl pages from archdaily - but you can use the exact same structure to crawl any paginated website. 

The parse method gets called once per page in our start pages. You can also run this recursively to scrape pages with 'next' buttons etc. 

We define the parse_project method to tell our spider what to scrape. 

## (Optional) Use Google DevTools to write your own scrapy
(TODO: Tutorial using chrome to inspect html items)

## Running the spider 

Open a new terminal and navigate to the acadiascraper folder. Then run the following command. 

```bash
cd acadiascraper
scrapy crawl archdaily-spider -o output.json
```

The spider will save any images it find to the output directory we specified in settings.py, and will create a json file with all of our data. 