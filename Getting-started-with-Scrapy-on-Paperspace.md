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
   'scrapy.contrib.pipeline.images.FilesPipeline': 1,
}
```