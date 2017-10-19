Note that most of these instructions are a simplified version of this tutorial https://github.com/althonos/instaLooter

##Installation
InstaLooter is available on PyPI to install with pip. If you are not familiar with the package management of the Python ecosystem, please see the Installation page of the online documentation. Yet, you will probably end up using the following command:

```bash
pip install --user instaLooter
```
##Logging in and out
Before scraping any content you have to login on Instagram through instaLooter. (If you don't have an Instagram account you can sign up here https://www.instagram.com)

Use the login subcommand (python -m instaLooter login) to interactively login using your username and password.
give a --username (and, if you want, a --password) argument to any of the download commands.
In both cases, a session cookie will be created in the system temporary folder. To delete it and close your session on the server, use the logout subcommand.

##Usage
InstaLooter comes with its CLI:

```bash
$ instaLooter <username> [<directory>] [options]
$ instaLooter (hashtag <hashtag> <directory> [options]
$ instaLooter post <post_token> <directory> [options]
$ instaLooter batch <batch_file>
```