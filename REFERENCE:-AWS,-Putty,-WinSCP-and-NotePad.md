## Launching an Instance on AWS

1. Go to the management console : http://console.aws.amazon.com/console/home
2. Go to Compute / EC2
3. Go to Create Instance / Launch Instance
4. Choose your image. We will be using: *Deep Learning AMI Ubuntu Version 2.3_Sep2017 - ami-35e9cb50*
5. Ensure it is running on the free tier (t2.micro)
6. click Launch (note: you might get a *not free tier eligible* warning... but don't worry.)
7. When asked, choose *Create a new key pair* and call it *RMIT-ACADIA-yourname*
8. Download the private key file (.pem)
9. Click Launch
10. Click View instances.
11. Give the image a name to help identify it, for example, yourname-purpose

You can use the instances console for tasks such as stopping and starting the instance, as well as creating images, configuring security and getting required data for SSH access.

## Configuring PuTTY (SSH client)
*refer http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html and http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html*

The first time we use a new key, we have to generate a .ppk from the .pem file:
1. Start PuTTYgen.exe (Start > All Programs > PuTTY > PuTTYgen).
2. Click Load, and find the .pem file from when the instance was launched
4. Click Save Private Key (use the same filename but with the .ppk extension). 

Ensure that you don't lose this key as you will not be able to access your instances without it.

To create a new session and remote in:

1. Select the instance in the AWS instances list (management console)
2. Copy the Public DNS (IPv4)
3. Start PuTTY.exe
4. Set the 'Host Name' as ubuntu@*public_dns*
5. In the 'Category' panel, under Connection > SSH > Auth, locate the private key (.ppk) created earlier
6. Go back to Session, and under 'Saved Sessions' type the name of the instance and click Save.
7. Click Open

## Configuring WinSCP (FTP client)
1. Launch WinSCP
2. Click 'Manage'
3. Enter ubuntu@*public_dns* as the host name
4. Click Advanced and go to SSH > Authentication and locate your private key (.ppk)
5. Click 'OK' and 'Save'. Use the aws image name as the site name
6. Click Login.

## Configuring Notepad++ (FTP text editor)
1. Launch Notepad++
2. Go to Plugins > NppFTP >  Show NppFTP Window
3. Click the Gear icon and go to Profile Settings
4. Click Add New and name it the same as your aws image name
5. Under Hostname enter the public DNS and under user name enter *ubuntu*
6. Change the Connection Type to SFTP
7. Under Authentication locate the private key (.pem) file, and check 'Try Private Key Authentication'
8. Click close and then the connect icon