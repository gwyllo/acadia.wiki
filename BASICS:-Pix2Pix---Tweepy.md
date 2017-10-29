Using the up to date image and/or git

`cd ~/acadia/pix2pix`

## Test the model
Put training image pairs `/datasets/$dataset_name/train/`
`bash train.sh $dataset_name $model_name`

## Load the display
In a new terminal:
`bash display.sh`

## Test the model
Put images in `/datasets/$dataset_name/single/`  
`bash test.sh $dataset_name $model_name`  
Results will be in `/results/$model_name/images/`

## Set up a twitter bot
Copy `image2imagebot.py` and `twittersecrets.py` to `~/acadia/pix2pix`  
Update twittersecrets.py accordingly  

## Run the bot to respond to posts containing an image
`python image2imagebot.py ./single.sh`


