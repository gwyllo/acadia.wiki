# Content

Setting up an http server on the paperspace machine to host files. Local applications can upload and download files to and from this machine (examples in C# and Python). this should work in 14.04 and 16.04

# On remote Paperspace machine

* Go to directory that you want to share

`cd <path-to-directory>`

* Download SimpleHTTPServerWithUpload.py into that directory (all in one line)

`wget https://gist.githubusercontent.com/UniIsland/3346170/raw/059aca1d510c615df3d9fedafabac4d538ebe352/SimpleHTTPServerWithUpload.py`
***
* In another tab: Download and unzip ngrok

`cd <whereever>`

`wget https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-amd64.zip`

`unzip ngrok-stable-linux-amd64.zip`

`rm ngrok-stable-linux-amd64.zip`

* And run ngrok

`./ngrok http 8000`

You will be shown an overview and log of the traffic. copy the address "http://xyzabc.ngrok.io". This is your public URI. You can open it in your browser and paste pass it to any code where you need it.

***
* back to first tab: Start up that HTTP Server

`python SimpleHTTPServerWithUpload.py`

Now you have a Python http server running that handles incoming messages and files. ngrok forms the connection to the public network. Have fun!

Whenever you want to start up the server again just run SimpleHTTPServerWithUpload.py and ngrok in two different terminal tabs.

# On local machine

Put the following code snippets wherever you need them:

C#

    string serverAddress = "https://xyzabc.ngrok.io/";
    string pathToDirectory = "pics/incoming/"; //make sure this path actually exists on the server
    Uri myUri = new Uri(serverAddress + pathToDirectory);

    System.Net.WebClient myClient = new System.Net.WebClient();
    myClient.UploadFileAsync(myUri, pathToLocalFile);

Python (not tested)

    import requests
    
    uri = 'https://xyzabc.ngrok.io/pics/incoming/';
    files = {'file': open(path_to_local_file, 'r')}
    r = requests.post(uri, files=files)