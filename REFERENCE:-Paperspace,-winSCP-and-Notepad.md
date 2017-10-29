# Paperspace
### When creating the image:
- No to public IP - we will add this later.
- Promo code for $10 credit: OILPN8

### After creating the image:
- Go into the machine settings and:
- Add a public IP address.
- Disable automatic snapshots. These cost $1 (for a 5gb image)
- Rename the machine

### After launching the image:
- [Change display size](https://paperspace.zendesk.com/hc/en-us/articles/236411027-Change-resolution-resize-Linux-desktop)
- Change account password in terminal using *passwd*. You were emailed the generated password. I am using *rmit2017!*

### General notes
- Remember to shut down unused GPU images.
- Need to contact support for more powerful GPU machines (P6000)
- Need to contact support for more than 5 concurrent machines

# WinSCP
### Connecting
- Hostname is public IP Address
- Username is paperspace
- Password was emailed to you, or changed by you as per above

### Transfer notes
- I suggest using transfer in background.
- You can increase the number of simultaneous transfers to help speed things up.
- You can also upload a zip and extract it which is a little faster.

# Notepad++
### Connecting

- Open Notepad++ and go to Plugins > NPPFTP > Show Window
- Click on the cog in the window and go to Profile Settings
- Create a new profile called Paperspace
- Enter the public ip of your Paperspace instance in the host name setting
- Enter port as 22
- Enter username as paperspace
- Enter your password and click ok
- Click on the plug icon in the same NPPFTP window
- Click on the Paperspace profile to connect. You may need to re-enter your password.
