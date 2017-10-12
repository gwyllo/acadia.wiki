# Getting Started with PyTorch and Pix2Pix

refer `https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix`

### Installation
Install pytorch, torchvision, pytorch vision  
`cd ~\src`  
`sudo pip install http://download.pytorch.org/whl/cu80/torch-0.2.0.post3-cp27-cp27mu-manylinux1_x86_64.whl`  
`sudo pip install torchvision`  
`git clone https://github.com/pytorch/vision`  
`cd vision`  
`python setup.py install`  
`git clone https://github.com/pytorch/vision`  
`cd vision`  
`python setup.py install`  

### Install python libraries visdom and dominate.
`sudo pip install visdom`  
`sudo pip install dominate`  

### Clone pytorch-CycleGAN-and-pix2pix repo  
Clone pix2pix repo into ml folder:  
`cd ~`  
`mkdir ml`  
`cd ml`  
`git clone https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix`  

Rename it for convenience:  
`mv pytorch-CycleGAN-and-pix2pix pcg`  
`cd pcg`  

### Upload some training data  
Formatted as [A][B] as one image (squares)  
To `~.\ml\pcg\datasets\<your_dataset_name>`

### Train the model
`python train.py --dataroot ./datasets/<your_dataset_name> --name <your_dataset_name>_gen --model pix2pix --which_model_netG unet_256 --which_direction BtoA --lambda_A 100 --dataset_mode aligned --no_lsgan --norm batch --pool_size 0`

### View the model  
`python -m visdom.server`  
Open browser and visit `localhost:8097`

### Create some bash scripts to automate the commands 
#### For training  
`cd ~ml\pcg\`  
`nano train.sh`
Paste the following and update `<your_dataset_name>`:  
`python train.py --dataroot ./datasets/<your_dataset_name> --name <your_dataset_name>_gen --model pix2pix --which_model_netG unet_256 --which_direction BtoA --lambda_A 100 --dataset_mode aligned --no_lsgan --norm batch --pool_size 0`  
Save with `Ctrl+Z` and `Ctrl+Y`  

Make it executable with `chmod +x train.sh`  

#### For display
`cd ~ml\pcg\`  
`nano display.sh`
Paste the following:  
`python -m visdom.server`  
Save with `Ctrl+Z` and `Ctrl+Y`  

Make it executable with `chmod +x display.sh`  

### Working with bigger images  
To work with bigger images we need to add two more layers to the network, sampling from 256>512 and 512>1024.

Edit the file at `~ml\pcg\models\networks.py`  

Add the lines to the `define_G` function on line 119:  
```
elif which_model_netG == 'unet_512':
    netG = UnetGenerator(input_nc, output_nc, 9, ngf, norm_layer=norm_layer, use_dropout=use_dropout, gpu_ids=gpu_ids)
elif which_model_netG == 'unet_1024':
    netG = UnetGenerator(input_nc, output_nc, 10, ngf, norm_layer=norm_layer, use_dropout=use_dropout, gpu_ids=gpu_ids)
```

You can then run the model at higher resolutions, but note that you need to match loadsize and finesize to unet size.  
`python train.py --dataroot ./datasets/<your_dataset_name> --name <your_dataset_name>_gen2 --model pix2pix --which_model_netG unet_1024 --loadSize 1054 --fineSize 1024 --which_direction AtoB --lambda_A 100 --dataset_mode aligned --no_lsgan --norm batch --pool_size 0`