Using the up to date image and/or git

`cd ~/acadia/pix2pix`

## Upload datasets
Images should be side by side square images [A][B]  
Default training direction is BtoA  
In `/datasets/acadia/` create folders train, val, test, and single.  

## Train the model
Put training image pairs `/datasets/acadia/train/`  
`bash train.sh acadia acadia`  

## Load the display
In a new terminal:
`bash display.sh`

## Test the model
Put images in `/datasets/acadia/single/`  
`bash test.sh acadia acadia`  
Results will be in `/results/acadia/images/`

## Set up a twitter bot
Copy `image2imagebot.py` and `twittersecrets.py` to `~/acadia/pix2pix`  
Update twittersecrets.py accordingly  

### Create a secrets file 
Create the file `~/acadia/pix2pix/twittersecrets.py` with the following values relevant to your account:
```
# twittersecrets.py
handle = '@your_twitter'
consumer_key = 'your_data'
consumer_secret = 'your_data'
access_token = 'your_data'
access_secret = 'your_data'
```

### Run the bot
`cd ~/acadia/pix2pix`  
`python image2imagebot.py ./single.sh`