Create a new file in `~/acadia/pix2pix` called `continue_train.sh`  

In this file place the contents:  
```
python train.py --dataroot ./datasets/$1 --name $2 --model pix2pix --which_model_netG unet_1024 --loadSize 1054 --fineSize 1024 --which_direction AtoB --lambda_A 100 --dataset_mode aligned --no_lsgan --norm batch --pool_size 0 --display_freq 20 --continue_train
```

Make the file executable; right click > properties > permissions > executable  or `chmod +x continue_train.sh`  
  
Continue training by running the command `bash continue_train.sh acadia acadia`  
