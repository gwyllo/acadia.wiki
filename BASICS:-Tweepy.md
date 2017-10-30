## Creating a Twitter account
[Create a twitter account](https://twitter.com/signup?lang=en) and follow the prompts.
Make sure you [link your mobile phone](https://twitter.com/settings/add_phone) when creating your account.

### Getting Developer / Consumer Twitter Keys
Head to the twitter [API Developer Page](https://apps.twitter.com/app/new) to create an application so that you can get access to your Twitter Keys. Input the following information to create your app:

`Name: (abritrary)`  
`Description: Following tweepy tutorial`  
`Website: http://2017.acadia.org/`  

Once you've created your app in the following screen click the 'Keys and Access Tokens' tab.  
At the bottom of the page click 'Create my access token' to generate your Access keys.  
From this page you will require:

`Consumer Key (API Key)`  
`Consumer Secret (API Secret)`  
`Access Token`  
`Access Token Secret`

To access your apps in future go to [https://apps.twitter.com/](https://apps.twitter.com/)

## Hello World

Create a new directory `~acadia/tweepy-example` and create two new files `twittertextbot.py` and `twittersecrets.py`. Replace the values with your own

``` python
# twittersecrets.py

handle = '@you'
consumer_key = 'your_key'
consumer_secret = 'your_secret'
access_token = 'your_token'
access_secret = 'your_secret'
```

``` python
# twittertextbot.py

import tweepy

# import our keys
from twittersecrets import *

# connect to twitter using our keys
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_secret)
api = tweepy.API(auth)

api.update_status(status="Hello World!")
```

Run the bot with `python twittertextbot.py`

## Listening and responses
``` python
# twittertextbot.py

import tweepy

# import our keys
from twittersecrets import *

# connect to twitter using our keys
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_secret)
api = tweepy.API(auth)

#create a class inherithing from the tweepy  StreamListener
class BotStreamer(tweepy.StreamListener):
    # Called when a new status arrives which is passed down from the on_data method of the StreamListener
    def on_status(self, status):
        username = status.user.screen_name 
        status_id = status.id
        # ignore replies - direct tweets only to stop chains

        if status.in_reply_to_status_id_str is None:
            print ("responding to @"+username)
            api.update_status("Thanks for the tweet @"+username+"!", in_reply_to_status_id=status_id)
        else:
            print ("ignoring reply from @"+username)

# Instantiate the class
myStreamListener = BotStreamer()
# Set up a stream
stream = tweepy.Stream(auth, myStreamListener)
print ("Listening for "+handle)
# Listen for our twitter handle
stream.filter(track=[handle])
print ("Finished.")
```

### Tips
If you hit errors, or the listener fails to close properly, you may need to kill the processes manually with `pkill -9 python`.