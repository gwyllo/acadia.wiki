Note that most of these instructions are a simplified version of the [instaLooter](https://github.com/althonos/instaLooter) git 

## Installation
The following will install instaLooter on a linux machine from scratch. Note that most of these instructions are from the [instaLooter online documentation](http://instalooter.readthedocs.io/en/latest/usage.html). If you are using our ACADIA ML Image you can skip these steps - instaLooter is already installed for you.

```bash
pip install --user instaLooter
```
## Logging in and out
Before scraping any content you have to login on Instagram through instaLooter. (If you don't have an Instagram account you can sign up [here](https://www.instagram.com). Once you have signed up to instagram navigate to the instaLooter directory in the terminal using the command `cd ml/instaLooter` use the login subcommand `python -m instaLooter login` to interactively login using your instagram username and password.

## Usage
InstaLooter comes with its CLI making it really easy to use:

```bash
python -m instaLooter <username> [<directory>] [options]
python -m instaLooter hashtag <hashtag> <directory> [options]
python -m instaLooter post <post_token> <directory> [options]
python -m instaLooter batch <batch_file>
```

## Examples

To download all pictures from the uglybelgianhouses instagram profile into the current directory in a folder named scrape01:

`python -m instaLooter uglybelgianhouses scrape01`

To download all pictures from the #concrete hashtag into the current directory in a folder named scrape01:

`python -m instaLooter hashtag concrete scrape01`

