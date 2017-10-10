## Installation
The following will install StackGAN (for high resolution image generation), cvpr2016 (for training text encodings) and icml2016 (for text-image embedding).

```bash
git clone https://github.com/hanzhanggit/StackGAN
git clone https://github.com/reedscot/cvpr2016
git clone https://github.com/reedscot/icml2016
```

## Not Birds and Not Flowers: Working with a new data set
- First train a text-image encoder using reedscot's cvpr2016 repository and the instructions [here](https://github.com/reedscot/cvpr2016). 
- Then train a text-image embedding model using reedscot's icml2016 repository. It is worth reading the [paper on arxiv](https://arxiv.org/pdf/1605.05396.pdf) that describes the model.
- This trained model should then be able to be used with StackGAN

## Generating images from attribute vectors
See github repository [here](https://github.com/xcyan/eccv16_attr2img)