##What you will need
* Download BlockyTalky coder image for release v0.4.1 https://tufts.box.com/bt-0-4-1-img
* BlockyTalky synth + an SD card

## How to copy image to SD card
_NOTE: this process will delete everything on the SD card ,so make sure that you copy any custom code that you want_  
_These instructions are for OSX and Linux_

* Pop SD card out and insert into computer  
* Unmount Boot (or CODER) by going into Disk Utility and unmounting there  
* expand downloaded zip file before copying to SD card  
* pull up terminal   
* type in `diskutil list`  
* look for partition with both windows “FAT_32 boot” and Linux partition in this example, we have dev4  
* Go to downloads directory on command line `cd ~/Downloads/`  
* type in `sudo dd if=bt_v0.4.1.img of=/dev/rdisk4 bs=1m`
  * in this example we are using dev4, but if you are not then replace `of=/dev/rdisk4` with the correct number to avoid corrupting important data! 
  * if using a version different than above, replace v0.4.1 with the correct version number 
  * on Linux it is `bs=1M` not `bs=1m`  
* some macs and linux distros will show you progress if you press “control + t"  
* boot off of SD card  
* Eject SD Card (either from Finder or Disk Utility)  

##Connecting to the Pi

If the above steps were done correctly, when the Pi is booted up a wifi named "CoderConfig" should show up on your list of networks 
Go to network preferences and connect to the CoderConfig wifi

####SSHing into the Pi
* After you've connected to CoderConfig, look for the IP Address under “Status” of network preferences    
* If the IP address of the CoderConfig device is, for example, **192.168.0.28**, you will want to ssh into **192.168.0.1**  
* ssh in with the username 'pi' `ssh pi@<IP_ADDRESS>`  
* password is same as LPC wifi  
* cd into the BOOT partition `cd /boot`
* edit the file "hostname.txt" and update it with the name labeled on the synthesizer
* go into etc directory  `cd /etc`
* go to raspberry pi software config tool `sudo raspi-config`  
* Choose the option expand file system  
* Go to "Advanced Settings" and then change hostname to whatever fun name we’ve called the pi (ex. roadrunner)  
* Go to the third option and then highlight enable console and press OK  
* Select finish and reboot 
