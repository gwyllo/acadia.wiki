# Getting Started with PyTorch and Pix2Pix

refer `https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix
misc note: `https://stackoverflow.com/questions/455037/convert-tabs-to-spaces-in-notepad

### Installation
Install pytorch, torchvision, pytorch vision  

```bash
cd ~\src
sudo pip install http://download.pytorch.org/whl/cu80/torch-0.2.0.post3-cp27-cp27mu-manylinux1_x86_64.whl
sudo pip install torchvision
git clone https://github.com/pytorch/vision
cd vision
python setup.py install
git clone https://github.com/pytorch/vision
cd vision
python setup.py install
```

### Install python libraries visdom and dominate.
```bash
sudo pip install visdom
sudo pip install dominate
```

### Clone pytorch-CycleGAN-and-pix2pix repo  
Clone pix2pix repo into ml folder:  

```bash
cd ~
mkdir ml
cd ml
git clone https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix
```

Rename it for convenience:  
```bash
mv pytorch-CycleGAN-and-pix2pix pcg
cd pcg 
```

### Upload some training data  
Formatted as [A][B] as one image (squares)  
To `~.\ml\pcg\datasets\<your_dataset_name>`

### Train the model

```bash
python train.py --dataroot ./datasets/<your_dataset_name> --name <your_dataset_name>_gen --model pix2pix --which_model_netG unet_256 --which_direction BtoA --lambda_A 100 --dataset_mode aligned --no_lsgan --norm batch --pool_size 0
```

### View the model  
```bash
python -m visdom.server
```
Open browser and visit `localhost:8097`

### Create some bash scripts to automate the commands 
#### For training  

```bash
cd ~ml\pcg\
nano train.sh
```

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

### test.sh
```
python test.py --dataroot ./datasets/$1 --name $2 --model pix2pix --which_model_netG unet_1024 --loadSize 1054 --fineSize 1024 --which_direction BtoA --dataset_mode single --norm batch
```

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

### Testing single images  
We will write a quick script to duplicate and combine the single image into side by side.  
Install openCV to combine the images:  
`sudo pip install opencv-python`  

Create a file `~\ml\pcg\combine_singular.py`:  
```
from pdb import set_trace as st
import os
import numpy as np
import cv2
import argparse

parser = argparse.ArgumentParser('create image pairs')
parser.add_argument('--input_dir', dest='input_dir', help='input directory for image A', type=str, default='./datasets/archdaily_sketches/single')
parser.add_argument('--output_dir', dest='output_dir', help='output directory', type=str, default='./datasets/archdaily_sketches/test')
parser.add_argument('--num_imgs', dest='num_imgs', help='number of images',type=int, default=1000000)
args = parser.parse_args()

for arg in vars(args):
    print('[%s] = ' % arg,  getattr(args, arg))

splits = os.listdir(args.input_dir)
pth_in = args.input_dir
pth_out = args.output_dir

if not os.path.isdir(pth_out):
        os.makedirs(pth_out)

for sp in splits:
    img_src_path = os.path.join(pth_in, sp)
    img_tar_path = os.path.join(pth_out, sp)
    print('processing image from '+img_src_path+' to '+img_tar_path)
    im = cv2.imread(img_src_path, cv2.IMREAD_COLOR)
    if im is not None:
        im_AB = np.concatenate([im, im], 1)
        cv2.imwrite(img_tar_path, im_AB)
    else:
        print "Could not load file: "+img_src_path
```

Insert the following to `~\ml\pcg\test.py` on line 14, below `opt_no_flip=True`:  
```
import subprocess

def execute_shell(cmd):
	print("... Executing command: "+cmd)
	p = subprocess.Popen(cmd, shell=True, stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
	for c in iter(p.stdout.readline, ''):
		print(c)
	p.wait()

if (opt.dataset_mode=="single"):
    execute_shell("python combine_singular.py --input_dir "+opt.dataroot+"/single/ --output_dir "+opt.dataroot+"/test/")
    opt.dataset_mode="aligned"
```

When you test the model, test with the flag `dataset_mode single`.  
Your source images should now be `~\ml\pcg\datasets\<your_dataset_name>\single\<your_image.jpg>`  
Combined images will be located in `~\ml\pcg\datasets\<your_dataset_name>\test\<your_image.jpg>`  
And results with be `--results_dir`, typically `./results`

### Connecting to twitter
refer `https://scotch.io/tutorials/build-a-tweet-bot-with-python`  

Install tweepy: 
`sudo pip install tweepy`  

Create the following files in `~\ml\pcg\`  
```
# secrets.py
consumer_key = 'your_consumer_key'
consumer_secret = 'your_consumer_secret '
access_token = 'your_access_token '
access_secret = 'access_secret '
```

```
# bots.py

# requirements: tweepy (pip install tweepy)

# example built from examples:
# https://scotch.io/tutorials/build-a-tweet-bot-with-python

# the name of the acc
tracking_tag = '@newskeee'
dataset_name="archdaily_sketches"
model_name="archdaily_sketches_gen2"
ml_script = 'test.sh'

# defaults
results_dir = "./results/"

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
import random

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
    randImageId = str(int(random.random()*1000000000))
    
    extension = filename.split(".")[-1]
    newfilename = "./datasets/"+dataset_name+"/single/twitter_"+randImageId+".png"
    # remove all files in the source directories - these get backed up anyway 
    execute_shell("rm "+"./datasets/"+dataset_name+"/test/*")
    execute_shell("rm "+"./datasets/"+dataset_name+"/single/*")
    # move our file to the test directory directory source
    execute_shell("mv "+filename+" "+newfilename)
    # execute the ml script
    execute_shell("./"+ml_script)
    return results_dir+model_name+"/test_latest/images/twitter_"+randImageId+"_fake_B.png"


# create a class inheriting from the tweepy  StreamListener
class BotStreamer(tweepy.StreamListener):   
    def on_status(self, status):
        #dont respond to replies, only new tweets
        #if status.in_reply_to_user_id_str is None:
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
        #else:
        #   print (">>>> IGNORING RETWEET ------------------------------------")
        #   print (status.text)
        #   print ("END ------------------------------------")
#

print ("INITIALISING     <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
myStreamListener = BotStreamer()
print("... Listening for..."+tracking_tag)
stream = tweepy.Stream(auth, myStreamListener)
stream.filter(track=[tracking_tag])
print ("SESSION ENDED    <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<")
```


### Arguments
#### General
```
        self.parser.add_argument('--dataroot', required=True, help='path to images (should have subfolders trainA, trainB, valA, valB, etc)')
        self.parser.add_argument('--batchSize', type=int, default=1, help='input batch size')
        self.parser.add_argument('--loadSize', type=int, default=286, help='scale images to this size')
        self.parser.add_argument('--fineSize', type=int, default=256, help='then crop to this size')
        self.parser.add_argument('--input_nc', type=int, default=3, help='# of input image channels')
        self.parser.add_argument('--output_nc', type=int, default=3, help='# of output image channels')
        self.parser.add_argument('--ngf', type=int, default=64, help='# of gen filters in first conv layer')
        self.parser.add_argument('--ndf', type=int, default=64, help='# of discrim filters in first conv layer')
        self.parser.add_argument('--which_model_netD', type=str, default='basic', help='selects model to use for netD')
        self.parser.add_argument('--which_model_netG', type=str, default='resnet_9blocks', help='selects model to use for netG')
        self.parser.add_argument('--n_layers_D', type=int, default=3, help='only used if which_model_netD==n_layers')
        self.parser.add_argument('--gpu_ids', type=str, default='0', help='gpu ids: e.g. 0  0,1,2, 0,2. use -1 for CPU')
        self.parser.add_argument('--name', type=str, default='experiment_name', help='name of the experiment. It decides where to store samples and models')
        self.parser.add_argument('--dataset_mode', type=str, default='unaligned', help='chooses how datasets are loaded. [unaligned | aligned | single]')
        self.parser.add_argument('--model', type=str, default='cycle_gan',
                                 help='chooses which model to use. cycle_gan, pix2pix, test')
        self.parser.add_argument('--which_direction', type=str, default='AtoB', help='AtoB or BtoA')
        self.parser.add_argument('--nThreads', default=2, type=int, help='# threads for loading data')
        self.parser.add_argument('--checkpoints_dir', type=str, default='./checkpoints', help='models are saved here')
        self.parser.add_argument('--norm', type=str, default='instance', help='instance normalization or batch normalization')
        self.parser.add_argument('--serial_batches', action='store_true', help='if true, takes images in order to make batches, otherwise takes them randomly')
        self.parser.add_argument('--display_winsize', type=int, default=256,  help='display window size')
        self.parser.add_argument('--display_id', type=int, default=1, help='window id of the web display')
        self.parser.add_argument('--display_port', type=int, default=8097, help='visdom port of the web display')
        self.parser.add_argument('--display_single_pane_ncols', type=int, default=0, help='if positive, display all images in a single visdom web panel with certain number of images per row.')
        self.parser.add_argument('--no_dropout', action='store_true', help='no dropout for the generator')
        self.parser.add_argument('--max_dataset_size', type=int, default=float("inf"), help='Maximum number of samples allowed per dataset. If the dataset directory contains more than max_dataset_size, only a subset is loaded.')
        self.parser.add_argument('--resize_or_crop', type=str, default='resize_and_crop', help='scaling and cropping of images at load time [resize_and_crop|crop|scale_width|scale_width_and_crop]')
        self.parser.add_argument('--no_flip', action='store_true', help='if specified, do not flip the images for data augmentation')
        self.parser.add_argument('--init_type', type=str, default='xavier', help='network initialization [normal|xavier|kaiming|orthogonal]')
```
#### Training
```
self.parser.add_argument('--display_freq', type=int, default=100, help='frequency of showing training results on screen')
        self.parser.add_argument('--print_freq', type=int, default=100, help='frequency of showing training results on console')
        self.parser.add_argument('--save_latest_freq', type=int, default=5000, help='frequency of saving the latest results')
        self.parser.add_argument('--save_epoch_freq', type=int, default=5, help='frequency of saving checkpoints at the end of epochs')
        self.parser.add_argument('--continue_train', action='store_true', help='continue training: load the latest model')
        self.parser.add_argument('--epoch_count', type=int, default=1, help='the starting epoch count, we save the model by <epoch_count>, <epoch_count>+<save_latest_freq>, ...')
        self.parser.add_argument('--phase', type=str, default='train', help='train, val, test, etc')
        self.parser.add_argument('--which_epoch', type=str, default='latest', help='which epoch to load? set to latest to use latest cached model')
        self.parser.add_argument('--niter', type=int, default=100, help='# of iter at starting learning rate')
        self.parser.add_argument('--niter_decay', type=int, default=100, help='# of iter to linearly decay learning rate to zero')
        self.parser.add_argument('--beta1', type=float, default=0.5, help='momentum term of adam')
        self.parser.add_argument('--lr', type=float, default=0.0002, help='initial learning rate for adam')
        self.parser.add_argument('--no_lsgan', action='store_true', help='do *not* use least square GAN, if false, use vanilla GAN')
        self.parser.add_argument('--lambda_A', type=float, default=10.0, help='weight for cycle loss (A -> B -> A)')
        self.parser.add_argument('--lambda_B', type=float, default=10.0, help='weight for cycle loss (B -> A -> B)')
        self.parser.add_argument('--pool_size', type=int, default=50, help='the size of image buffer that stores previously generated images')
        self.parser.add_argument('--no_html', action='store_true', help='do not save intermediate training results to [opt.checkpoints_dir]/[opt.name]/web/')
        self.parser.add_argument('--lr_policy', type=str, default='lambda', help='learning rate policy: lambda|step|plateau')
        self.parser.add_argument('--lr_decay_iters', type=int, default=50, help='multiply by a gamma every lr_decay_iters iterations')
        self.parser.add_argument('--identity', type=float, default=0.0, help='use identity mapping. Setting identity other than 1 has an effect of scaling the weight of the identity mapping loss. For example, if the weight of the identity loss should be 10 times smaller than the weight of the reconstruction loss, please set optidentity = 0.1')
```

#### Testing
```
        self.parser.add_argument('--ntest', type=int, default=float("inf"), help='# of test examples.')
        self.parser.add_argument('--results_dir', type=str, default='./results/', help='saves results here.')
        self.parser.add_argument('--aspect_ratio', type=float, default=1.0, help='aspect ratio of result images')
        self.parser.add_argument('--phase', type=str, default='test', help='train, val, test, etc')
        self.parser.add_argument('--which_epoch', type=str, default='latest', help='which epoch to load? set to latest to use latest cached model')
        self.parser.add_argument('--how_many', type=int, default=50, help='how many test images to run')
```