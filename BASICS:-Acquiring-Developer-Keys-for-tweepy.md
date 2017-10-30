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

# import our keys
from twittersecrets import *

# connect to twitter using our keys
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)
api = tweepy.API(auth)

api.update_status(status="Hello World!")
```

Run the bot with `python twittertextbot.py`

## Listening and responses
``` python
# twittertextbot.py

# import our keys
from twittersecrets import *

# connect to twitter using our keys
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)
api = tweepy.API(auth)

api.update_status(status="Hello World!")
```
