## tweepy with pix2pix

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

Create the following files:
```
# bots.py
```

```
#secrets.py
```

### resolving crashes
If a python process crashes, but is still listening, you wont be able to start another. To force close it, use `pkill -9 python` to kill all python instances.