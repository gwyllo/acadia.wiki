# How to

## On remote (only if machine was not generated from CycleGAN template):


Install CycleGAN

* `cd ~`

* `mkdir AcadiaWS`

* `cd AcadiaWS`

* `git clone https://github.com/junyanz/CycleGAN`



Install CycleTraffic

* `cd ~/AcadiaWS`

* `git clone https://github.com/HeinzBenjamin/CycleTraffic`


## On local:

* Download content of `https://github.com/HeinzBenjamin/CycleTrafficLocal/` to a <directory-of-your-choice>

* open WinSCP -> connect to remote via sftp

* [inside WinSCP] on local browse to <directory-of-your-choice>/share/myPics_incoming; on remote browse to ~/AcadiaWS/CycleTraffic/share/myPics_outgoing

* Commands > Static Custom Commands > Keep Local Directory up to Date > Tick "Continue on error" and set interval to 5 sec > okay

* [inside WinSCP] on local browse to <directory-of-your-choice>/share/myPics_outgoing; on remote browse to ~/AcadiaWS/CycleTraffic/share/myPics_incoming

* Commands > Keep Remote Directory up to Date > Tick "Continue on error" and "Synchronize on start" > Start > Minimize

* Your local and remote directories are now constantly synchronized

* Open CycleTrafficLocal.3dm (Rhino) and CycleTrafficLocal.gh (Grasshopper)

* In the GH panel replace <directory-of-your-choice> with the actual path on your computer


## On remote:

* `cd ~/AcadiaWS/CycleTraffic`

* `sh watch_dir.sh`

* you should see the log

* (optionally) use `sh watch_dir.sh --verbose` for more information

## On local:

* as soon as you turn on the timer in CycleTrafficLocal.gh image exchange should start

* Edit "CycleTraffic.conf" in <directory-of-your-choice>/share/myPics_outgoing to change instructions for CycleGAN (models, image sizes etc.)




