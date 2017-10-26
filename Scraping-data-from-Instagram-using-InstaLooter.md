Note that most of these instructions are a simplified version of the [instaLooter](https://github.com/althonos/instaLooter) git 

## Installation
InstaLooter is available on PyPI to install with pip. If you are not familiar with the package management of the Python ecosystem, please see the Installation page of the [online documentation](http://instalooter.readthedocs.io/en/latest/usage.html). Yet, you will probably end up using the following command:

```bash
pip install --user instaLooter
```
## Logging in and out
Before scraping any content you have to login on Instagram through instaLooter. (If you don't have an Instagram account you can sign up [here](https://www.instagram.com)

Navigate to the instaLooter directory and use the login subcommand below to interactively login using your username and password.

`python -m instaLooter login`


## Usage
InstaLooter comes with its CLI:

```bash
python -m instaLooter <username> [<directory>] [options]
python -m instaLooter (hashtag <hashtag> <directory> [options]
python -m instaLooter post <post_token> <directory> [options]
python -m instaLooter batch <batch_file>
```


## Examples

Download all pictures from the instagram profile in the current directory:

`python -m instaLooter instagram`

Download all pictures from the instagram profile in the current directory in a folder named scrape01:

`python -m instaLooter instagram scrape01`

Download the latest 20 pictures or videos tagged with python to /tmp:

`python -m instaLooter hashtag python /tmp -n 20 -v -c MYLOGIN`

Download a single post from an url in the current directory:

`python -m instaLooter post "https://www.instagram.com/p/BFB6znLg5s1/"`

Use a configuration file to download from several account using custom parameters (see Batch mode):

`python -m instaLooter batch /path/to/a/config/file.ini`

See more on the Usage page of the online documentation.