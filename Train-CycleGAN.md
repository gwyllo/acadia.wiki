* Install CycleGAN (if not already there):

* `git clone https://github.com/junyanz/CycleGAN`

* `cd CycleGAN`

* `luarocks install https://raw.githubusercontent.com/szym/display/master/display-scm-0.rockspec`

* `luarocks install class`

* `DATA_ROOT=/path/to/data/ name=expt_name th train.lua`

* /path/to/data/ must point to a directory that contains four folders containing the images: trainA, trainB, testA, testB

* testA should contain about 10% of the number of images of trainA; the same is true for testB and trainB

* testA and trainA contain images of category training input; trainB and testB ae training outputs