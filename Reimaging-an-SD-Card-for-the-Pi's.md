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
* Using the command line navigate to the directory where you unzipped the image 
* type in `sudo dd if=bt_v0.4.1.img of=/dev/rdisk4 bs=1m`
  * in this example we are using dev4, but if you are not then replace `of=/dev/rdisk4` with the correct number to avoid corrupting important data! 
  * if using a version different than above, replace v0.4.1 with the correct version number 
  * on Linux it is `bs=1M` not `bs=1m`  
* some macs and linux distros will show you progress if you press “control + t"  
* boot off of SD card  
* Eject SD Card (either from Finder or Disk Utility)  

##Configuring and Connecting to the Pi

* If the above steps were done correctly, when the Pi is booted up a wifi named "CoderConfig" should show up on your list of networks 
* Go to network preferences and connect to the CoderConfig wifi
* To test your connection point your browser to http://coder.local/ (might just be http://coder/) or http://192.169.0.1, the BlockyTalky web interface should appear

####SSHing into the Pi
* After you've connected to CoderConfig, look for the IP Address under “Status” of network preferences    
* If the IP address of the CoderConfig device is, for example, **192.168.0.28**, you will want to ssh into **192.168.0.1**  
* ssh in with the username 'pi' `ssh pi@<IP_ADDRESS>`  
* password is same as LPC wifi  
* cd into the BOOT partition `cd /boot`
* cd into the coder_settings directory `cd coder_settings`
* edit the file "hostname.txt" and update it with the name labeled on the synthesizer (ex. roadrunner)
* go into etc directory  `cd /etc`
* go to raspberry pi software config tool `sudo raspi-config` 
![](http://s14.postimg.org/wwia7zzsx/raspiconfig.png) 
* Choose the option "Expand Filesystem"  
* Go to "Advanced Settings" and then change hostname to whatever we updated in the hostname.txt file earlier 
* Go to the third option and then highlight enable console and press OK  
* Select finish and reboot 
* Instead of pointing your browser to http://coder.local/ you will now be able to replace coder with whatever you updated the hostname to (ex. http://roadrunner.local/)
* For the synths you will want to reenable SonicPi to start up on boot, to do that you
  * Edit  `/etc/xdg/lxsession/LXDE-pi/autostart` and add the line `@sonic-pi` 
  * Run `sudo raspi-config` and enable boot to desktop GUI mode.
* For other configuration steps please visit https://github.com/LaboratoryForPlayfulComputation/blockytalky/wiki/Installing-BlockyTalky-on-a-Clean-Pi

####Changing the WiFi network
At this point we can only use BlockyTalky in our browser when we are connected to the CoderConfig wifi network, but we can change this so that we can use BlockyTalky with ANY available wifi network.

* Point your browser to the URL you've been using in the previous steps (ex. http://roadrunner.local/)
* In the upper right hand corner, click "More Options" and select "Coder" from the list of options
* This will navigate you to the Coder Configuration page
  * Your browser may barf at you and tell you your connection is unsafe, but don't worry about this and tell your browser to let you continue to the site
* In the upper right hand corner click the little gear settings button
![](http://s23.postimg.org/kqfzlaj8b/coder.jpg)
* Click the "Wifi Setup" button
![](http://s11.postimg.org/3zcmpvxr7/coder2.png)
* If you are prompted for a password, it is the same password we use for LPC network login
* Choose your preferred network from the list of available networks
  * Coder will take a minute or two to reconfigure and reboot
* Disconnect from the CoderConfig network and connect to the network you chose in the previous step
* If things worked correctly you should be able to connect to BlockyTalky using your new URL and wifi network. Yay!
