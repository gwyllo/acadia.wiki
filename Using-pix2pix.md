# Using pix2pix
refer *https://github.com/phillipi/pix2pix*

### Formats
- Upload datasets to the datasets folder. The structure should be [train, test, val] with train containing the side-by-side AB dataset.

### Training the model
- Ensure that you set a reasonable save frequency. On a basic paperspace gpu+ instance 50 epochs (~850 source) takes about 4 hours. Perhaps save every 10 epochs. Full set of options is below.

`DATA_ROOT=./datasets/mydataset name=mydataset_generation which_direction=BtoA save_epoch_freq=10 th train.lua`

### Viewing training
- Use torch display `th -ldisplay.start 8000 0.0.0.0` and visit in browser `localhost:8000`

### Testing a single image.
Since tests usually require a target, a couple of changes need to be made to allow testing of a single image. To do this, we will just use the original image twice - as the source and the target - which means we can run either AtoB or BtoA without code changes.

Changes:
- Insert `single_image = 1,` into `opt = {}` in test.lua (line 35) and train.lua
- Change `local function loadImage(path)` in `data/donkey_folder.lua` to the following:
```
local function loadImage(path)
   local input = image.load(path, 3, 'float')
   if opt.single_image== 0 then
     local h = input:size(2)
     local w = input:size(3)

     local imA = image.crop(input, 0, 0, w/2, h)
     local imB = image.crop(input, w/2, 0, w, h)
   
     return imA, imB
   end
   return input, input
end
```

Usage:
The source images should be in the *val* folder of mydataset  
*name* should match whatever it was called during training.  
`DATA_ROOT=./datasets/mydataset name=mydataset_generation which_direction=BtoA th test.lua`

### train.lua options:

```
opt = {
   DATA_ROOT = '',         -- path to images (should have subfolders 'train', 'val', etc)  
   batchSize = 1,          -- # images in batch  
   loadSize = 286,         -- scale images to this size  
   fineSize = 256,         --  then crop to this size
   ngf = 64,               -- #  of gen filters in first conv layer
   ndf = 64,               -- #  of discrim filters in first conv layer
   input_nc = 3,           -- #  of input image channels
   output_nc = 3,          -- #  of output image channels
   niter = 200,            -- #  of iter at starting learning rate
   lr = 0.0002,            -- initial learning rate for adam
   beta1 = 0.5,            -- momentum term of adam
   ntrain = math.huge,     -- #  of examples per epoch. math.huge for full dataset
   flip = 1,               -- if flip the images for data argumentation
   display = 1,            -- display samples while training. 0 = false
   display_id = 10,        -- display window id.
   display_plot = 'errL1',    -- which loss values to plot over time. Accepted values include a comma seperated list of: errL1, errG, and errD
   gpu = 1,                -- gpu = 0 is CPU mode. gpu=X is GPU mode on GPU X
   name = '',              -- name of the experiment, should generally be passed on the command line
   which_direction = 'AtoB',    -- AtoB or BtoA
   phase = 'train',             -- train, val, test, etc
   preprocess = 'regular',      -- for special purpose preprocessing, e.g., for colorization, change this (selects preprocessing functions in util.lua)
   nThreads = 2,                -- # threads for loading data
   save_epoch_freq = 50,        -- save a model every save_epoch_freq epochs (does not overwrite previously saved models)
   save_latest_freq = 5000,     -- save the latest model every latest_freq sgd iterations (overwrites the previous latest model)
   print_freq = 50,             -- print the debug information every print_freq iterations
   display_freq = 100,          -- display the current results every display_freq iterations
   save_display_freq = 5000,    -- save the current display of results every save_display_freq_iterations
   continue_train=0,            -- if continue training, load the latest model: 1: true, 0: false
   serial_batches = 0,          -- if 1, takes images in order to make batches, otherwise takes them randomly
   serial_batch_iter = 1,       -- iter into serial image list
   checkpoints_dir = './checkpoints', -- models are saved here
   cudnn = 1,                         -- set to 0 to not use cudnn
   condition_GAN = 1,                 -- set to 0 to use unconditional discriminator
   use_GAN = 1,                       -- set to 0 to turn off GAN term
   use_L1 = 1,                        -- set to 0 to turn off L1 term
   which_model_netD = 'basic', -- selects model to use for netD
   which_model_netG = 'unet',  -- selects model to use for netG
   n_layers_D = 0,             -- only used if which_model_netD=='n_layers'
   lambda = 100,               -- weight on L1 term in objective
}
```
