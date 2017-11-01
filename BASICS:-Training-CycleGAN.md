Put training images in `trainA` and `trainB` in `~/acadia/pix2pix/datasets/acadiacg`  

Create a shell script `train_cyclegan.sh` to execute training
```
dataset_name=acadiacg
model_name=acadiacg

python train.py --dataroot ./datasets/$dataset_name --name $model_name --model cycle_gan --no_dropout --display_freq 10
```

Make the file executable by right click > properties > permissions or `chmod +x train_cyclegan.sh`  

Start training with `bash train_cyclegan.sh`  
Start the display with `bash display.sh`  

### Hook it up to twitter
Create a file `~/acadia/pix2pix/singlecg.sh` with the contents:   
```

@TODO



```

Launch twitter the same as pix2pix with `python image2imagebot.py ./single.sh @-----------`