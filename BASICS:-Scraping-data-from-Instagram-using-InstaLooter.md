Note that most of these instructions are a simplified version of the [instaLooter](https://github.com/althonos/instaLooter) git 

## Installation
The following will install instaLooter on a linux machine from scratch. Note that most of these instructions are from the [instaLooter online documentation](http://instalooter.readthedocs.io/en/latest/usage.html). 
```
pip install --user instalooter
```
## Logging in and out
Before scraping any content you have to login on Instagram through instalooter. (If you don't have an Instagram account you can sign up [here](https://www.instagram.com). 

Once you have signed up to instagram execute the command `instalooter login` and follow the prompts in the terminal to login using your instagram username and password.

## Usage
```
instaLooter <username> [<directory>] [options]
instaLooter hashtag <hashtag> <directory> [options]
instaLooter post <post_token> <directory> [options]
instaLooter batch <batch_file>
```
## Examples

To download all pictures from the uglybelgianhouses instagram profile into the current directory in a folder named scrape01:
`instaLooter uglybelgianhouses scrape01`

To download all pictures from the #concrete hashtag into the current directory in a folder named scrape01:
`instaLooter hashtag concrete scrape01`

