## Content

Setting up a simple http server on the paperspace machine to host files. Local applications can upload and download files to and from this machine (examples in C# and Python)

## On remote Paperspace machine (should work for 14.04 and 16.04)

Start with updating OS

`sudo apt-get update --fix-missing`
***
Add Node.js PPA

`sudo apt-get install python-software-properties`

`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`
***
Install Node.js and NPM

`sudo apt-get install nodejs`
***
Install localtunnel

`sudo npm install -g localtunnel`
***
Go to directory that you want to share

`cd <path-to-directory>`
***
Put SimpleHTTPServerWithUpload.py into that directory

https://gist.github.com/3346170.git