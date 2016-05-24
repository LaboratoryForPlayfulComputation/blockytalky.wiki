Hello! Welcome to the amazing world of BlockyTalky. I, Annie, will be your guide. If you are here you are probably wondering how to get started using BlockyTalky. Well let's begin...  

## Things you will need
* Raspberry pi + an SD card
* USB WiFi adapter ([these](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/global/wireless_adapters_n150/ew-7811un) work great) 
* Downloaded and unzipped BlockyTalky image for release v0.4.1 https://tufts.box.com/bt-0-4-1-img  

## Installation
_NOTE: this process will delete everything on the SD card_  

#####OSX
* Pop SD card out of the pi and insert into your computer using a microSD card reader
* Open the Disk Utility application and unmount Boot on the SD card 
* pull up terminal   
* type the command `diskutil list`  
* a list of different disk partitions will show up. Look for the partition with both windows “FAT_32 boot” and Linux partition in this example, we have dev4  
* Using the command line navigate to the directory where you unzipped the image, for example if you downloaded the img file to the Downloads folder, you would use `cd ~/Downloads/`
* now type the command `sudo dd if=bt_v0.4.1.img of=/dev/rdisk4 bs=1m`
  * because we are using `sudo`, the terminal will prompt you to type in your user password
  * in this example we are using dev4, but if you are not then replace `of=/dev/rdisk4` with the correct number to avoid corrupting important data! 
  * if using a version different than above, replace v0.4.1 with the correct version number 
  * on Linux it is `bs=1M` not `bs=1m`  
* the terminal will seem frozen, but it's not. Some macs and linux distros will show you progress if you press “control + t". This may take a few minutes.    
* Eject SD Card (either from Finder or Disk Utility)
* Insert SD Card into the pi and insert your USB WiFi adapter into a free USB port on the pi

##Setting up WiFi

####Getting on the same network as the Pi
* If the above steps were successful, when the Pi is booted up a network named "CoderConfig" should show up on your list of available networks 
* Go to network preferences and connect to the CoderConfig wifi
* To test your connection point your browser to http://coder/, the BlockyTalky web interface should appear

####SSHing into the Pi
* open up the terminal
* type the command `ssh pi@coder`
  * If the hostname of "coder" cannot be resolved, look for the IP Address under “Status” of network preferences    
  * If the IP address of the CoderConfig device is, for example, **192.168.0.28**, you will want to ssh into **192.168.0.1**  
  * ssh in with the username 'pi' `ssh pi@<IP_ADDRESS>`  
* the default password is "Letmein!", this can be changed 
* once you're logged into type the command `cd /boot/coder_settings`
* edit the file "hostname.txt" and update it with the name you'd like to name the device (ex. "bubbles")
* navigate into the /etc directory,  `cd /etc`
* run the raspberry pi software config tool with the command `sudo raspi-config` 
  * once again, the default password is "Letmein!"  
* Choose "Advanced Settings" and then change hostname to whatever we updated in the hostname.txt file earlier (ex. "bubbles") 
* Choose the third option "Enable Boot to Desktop/Scratch"  
  * for synths (devices that can play music) choose "enable GUI" and press OK
  * for sensor units (devices that sensors can plug into) choose "enable console" and press OK
* Choose the option "Expand Filesystem"
* Select finish but do not reboot yet
* If you are creating a synths you will also want to enable SonicPi to start up on boot, to do that you edit `/etc/xdg/lxsession/LXDE-pi/autostart` and add the line `@sonic-pi` to the end (you will need sudo to do so)
* Now, once the Pi finishes booting up, instead of pointing your browser to http://coder/ you will now be able to replace coder with whatever you updated the hostname to (ex. http://bubbles/)

####Changing the Pi's default WiFi network
At this point we can only use BlockyTalky in our browser when we are connected to the CoderConfig wifi network, but we can change this so that we can use BlockyTalky with ANY available WiFi network (however, networks that use login portals through a browser will not work).

* Point your browser to the URL you've been using in the previous steps (ex. http://bubbles/)
* In the upper right hand corner of the page, click "More Options" and select "Coder" from the list of options
* This will navigate you to the Coder Configuration page
  * Your browser may barf at you and tell you your connection is unsafe, but don't worry about this and tell your browser to let you continue to the site
* In the upper right hand corner click the little gear settings button
* Click the "Wifi Setup" button
* If you are prompted for a password, it is the same as before, "Letmein!"
* Choose your preferred network from the list of available networks
  * Coder will take a minute or two to reconfigure and reboot
* Disconnect from the CoderConfig network and connect to the network you chose in the previous step
* If things worked correctly you should be able to connect to BlockyTalky using your new URL and wifi network. Yay!

## Writing your first BlockyTalky program
####Intro
On the lefthand side you will see a menu bar with options like "Time", "BT Messaging", "Music", etc. This is where you will find all of the blocks to use to build your BlockyTalky program. Here's a few terms you should know before we continue:  

**Blocks** - pieces that connect to each other to create code  
**Drawer** - contains different kinds of blocks  
**Workspace** - the main work area where you drag the blocks and create programs  
**BTU** - stands for BlockyTalky Unit  
**Motif** - a musical construct  
**Cue** - trigger a motif    
  
####Making your first sounds
#####Motif blocks
Click on the "Music" drawer and select "Motifs", find the "create motif "block. Drag it into your workspace.  
![](http://i.imgur.com/f3tZJCU.png)  
  
A BlockyTalky motif is a sequence of musical commands. With them you can create melodies, bass lines, drum tracks, etc using other Music blocks. 
![](http://i.imgur.com/NBrh8Kn.png)  
  
#####Play blocks
Now, go to the "Motifs" drawer again and find the "play ___ for ___ beats" block. A play block can take a few different types of arguments. It is capable of understanding MIDI notes, pitches, and also our own finger number system. For example, each of the blocks below will produce the same sounds. The first one is using MIDI numbers, and in MIDI 60 is equivalent to middle C. The second example is using pitch notes, the default is middle octave (i.e. "C" is equivalent to "C4", but "C5" would be an octave higher). The last example is using a "play in key" block where the user selects what key they want to compose in. The user can then use the numbers 1-7, and each of those numbers will map to a particular note within the key.  
![](http://i.imgur.com/iLfVMU1.png) ![](http://i.imgur.com/VSBX4DD.png) ![](http://i.imgur.com/gBeskgA.png) 
  
#####Putting music blocks inside of motifs
Okay, now put a "play" block inside of your "create motif" block. You should end up with something like this  
![](http://i.imgur.com/YoPODN7.png)  
  
#####Event blocks
Now that we've created our first motif, we need a way to tell our program when to play it. Open the drawer labeled "Time" and drag the "When I start" block into your workspace. Now go back to the "Music" drawer and select "Actions", find the "cue motif" block and drag it into your "When I start" block. Your workspace should now look like this  
![](http://i.imgur.com/lfSrJms.png)
  
#####Make some noise!
Now you're ready to make some music! In the top menu bar click "Upload" and then "Run", you should hear your motif play.