## Getting started

We've already installed scrapy and created a default project called acadiascraper. Within this project you can create your own custom spiders for scraping data from the web. To do this, you can copy+paste our the acadiaspider.py file in acadiascraper/spiders and rename this file to _nameofwebsite_spider.py

## Defining a spider name and start page

You will need to define a name for your spider to make it easy to run your script with scrapy. Change the class name and name property to something easy to remember:

```python
class _your_spider_name (self):
 name= "your_spider_name"
```

If your website follows the /page/#/ format then just change the domain in the make_requests_from_url method. Change the loop to tell scrapy how many pages to scrape. 

## Defining what to scrape

The parse() function defines what to do with each page returned from the make_requests_from_url function. You will need to specify the markup that links to individual projects / content pages.

The parse_project() function defines what data to save. You will need to define the markup that points to specific titles / image src / body text etc.

## Running your spider

Open a new terminal and navigate to the acadiascraper folder. Then run the following command. 

```bash
scrapy your_spider_name -o output.json
```

This will save all of your data to a json file called output. Any scraped files will be saved to output/full.