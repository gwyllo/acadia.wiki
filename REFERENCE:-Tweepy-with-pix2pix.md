## Tweepy with pix2pix
  
Please see https://scotch.io/tutorials/build-a-tweet-bot-with-python  
  
### Make a backup folder
Since we're removing data from our /val folder, let's back it up somewhere...  
`mkdir ~/ml/pix2pix/datasets/mydatasetname/val_old`

### Make a shell script to execute the model
Make a shell script to execute the model. `~/ml/pix2pix/pix2pix_eval.sh`  
`DATA_ROOT=./datasets/mydataset name=mydataset_generation which_direction=BtoA th test.lua`  

Make the script executable: `chmod +x pix2pix_eval.sh`

Install tweepy
`sudo pip install tweepy`

Install pillow
`sudo pip install Pillow`

Create the following files in the pix2pix folder:
```
# ~/pix2pix/bots.py
# requirements: tweepy (pip install tweepy)
# example built from examples:
# https://scotch.io/tutorials/build-a-tweet-bot-with-python

# the name of the acc
tracking_tag = '@newskeee'
dataset_name="your_dataset_folder_name"
model_name="your_model_name"
ml_script = 'pix2pix_eval.sh'

#subprocess to run shell script
import subprocess
# os for path management
import os

import random
from io import BytesIO
from secrets import *
import requests
import tweepy
from PIL import Image
from PIL import ImageFile

from secrets import *

ImageFile.LOAD_TRUNCATED_IMAGES = True

auth = tweepy.OAuthHandler(consumer_key, consumer_secret) # Twitter requires all requests to use OAuth for authentication
auth.set_access_token(access_token, access_secret) 
api = tweepy.API(auth)

# Called when a new status arrives which is passed down from the on_data method of the StreamListener
def tweet_image(url, username, status_id):
	print("... Loading image")
	filename = 'temp.png'
	# send a get request
	request = requests.get(url, stream=True)
	if request.status_code == 200:
		# read data from downloaded bytes and returns a PIL.Image.Image object
		i = Image.open(BytesIO(request.content))
		# Saves the image under the given filename
		i.save(filename)
		new_filename = process_image(filename)
		# scramble(filename)
		# Update the authenticated users status
		api.update_with_media(new_filename, status='@{0}'.format(username), in_reply_to_status_id=status_id)
	else:
		print("Error: Unable to download image")

def execute_shell(cmd):
	print("... Executing command: "+cmd)
	p = subprocess.Popen(cmd, shell=True, stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
	for c in iter(p.stdout.readline, ''):
		print(c)
	p.wait()
		
def process_image(filename):
	print("... Processing image")
	
	extension = filename.split(".")[-1]
	newfilename = "./datasets/"+dataset_name+"/val/twitter."+extension
	# back up all the old val images
	execute_shell("mv "+"./datasets/"+dataset_name+"/val/* "+"./datasets/"+dataset_name+"/val_old/")
	# remove all files in the val directory 
	execute_shell("rm "+"./datasets/"+dataset_name+"/val/*")
	# move our file to the val directory
	execute_shell("mv "+filename+" "+newfilename)
	# execute the ml script
	execute_shell("./"+ml_script)
	return "./results/"+model_name+"/latest_net_G_val/images/output/twitter.png"


# create a class inheriting from the tweepy	 StreamListener
class BotStreamer(tweepy.StreamListener):	
	def on_status(self, status):
		#dont respond to replies, only new tweets
		if status.in_reply_to_user_id_str is not None:
			username = status.user.screen_name
			status_id = status.id 
			
			print (">>>> TWEET RECEIVED ------------------------------------")
			print (status.text)
			
			 # entities provide structured data from Tweets including resolved URLs, media, hashtags and mentions without having to parse the text to extract that information
			if 'media' in status.entities:
				for image in status.entities['media']:
					tweet_image(image['media_url'], username, status_id)
			else:
				 print ("Error: Tweet did not contain any media")
			print ("END ------------------------------------")
		else:
			print (">>>> IGNORING RETWEET ------------------------------------")
			print (status.text)
			print ("END ------------------------------------")


print ("INITIALISING	 <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
myStreamListener = BotStreamer()
print("... Listening for..."+tracking_tag)
stream = tweepy.Stream(auth, myStreamListener)
stream.filter(track=[tracking_tag])
print ("SESSION ENDED    <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
```

```
# pix2pix/secrets.py
consumer_key = 'your_consumer_key'
consumer_secret = 'your_consumer_secret'
access_token = 'your_access_token'
access_secret = 'your_access_secret'
```

### Resolving Crashes
If a python process crashes, but is still listening, you wont be able to start another. To force close it, use `pkill -9 python` to kill all python instances.