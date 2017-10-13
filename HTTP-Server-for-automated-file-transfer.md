# Content

Setting up an http server on the paperspace machine to host files. Local applications can upload and download files to and from this machine (examples in C# and Python). this should work in 14.04 and 16.04

# On remote Paperspace machine

* Start with updating OS

`sudo apt-get update --fix-missing`
***
* Add Node.js PPA

`sudo apt-get install python-software-properties`

`curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`
***
* Install Node.js and NPM

`sudo apt-get install nodejs`
***
* Install localtunnel

`sudo npm install -g localtunnel`
***
* Go to directory that you want to share

`cd <path-to-directory>`
***
* Put SimpleHTTPServerWithUpload.py into that directory (all in one line)

`wget https://gist.githubusercontent.com/UniIsland/3346170/raw/059aca1d510c615df3d9fedafabac4d538ebe352/SimpleHTTPServerWithUpload.py`
***
* Start up that HTTP Server

`python -m SimpleHTTPServerWithUpload.py`
***
* In another tab: Run localtunnel

`lt --port 8000`

You should be shown a web address ending in 'xyzabc.localtunnel.me'. This is your public URI. Copy it!

# On local machine

Put the following code snippets wherever you need them:

C#

    string uri = "https://xyzabc.localtunnel.me/";
    string pathToDirectory = "pics/incoming/";
    string fullAddress = uri + pathToDirectory;

    System.Net.WebClient myClient = new System.Net.WebClient();
    myClient.UploadFileAsync(new Uri(fullAddress), pathToLocalFile);

Python (not tested)

    import requests
    
    uri = 'https://xyzabc.localtunnel.me/pics/incoming/';
    files = {'file': open(path_to_local_file, 'r')}
    r = requests.post(uri, files=files)