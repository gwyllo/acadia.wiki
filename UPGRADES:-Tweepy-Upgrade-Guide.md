Modding P5000 GPU for pix2pix/tweepy

Install OpenCV 
 
`pip install opencv-python`

Pull changes from the acadia git repository
`cd ~/acadia`  
`git reset`  
`git clean -f`  
`git pull`

  
  
  
  
  
  
  
  
And, if that doesn't work ....   

Edit the values in `single.sh`:  
```
dataset_name="acadia"
model_name="acadia"
```

Edit `combine_singular.py`:
Add parenthesis around the last print...

Comment out prints from image2imagebot.py and test.py...