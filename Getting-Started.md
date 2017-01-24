Hello! Welcome to the amazing world of BlockyTalky. If you are here you are probably wondering how to get started using BlockyTalky. If you get stuck at any time you can visit our [FAQ page](https://github.com/LaboratoryForPlayfulComputation/blockytalky/wiki/FAQs). Well, let's begin...  

## 1. Things you will need
* Raspberry pi + an SD card
* USB WiFi adapter ([these](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/global/wireless_adapters_n150/ew-7811un) work great) 
* [BrickPi](http://www.dexterindustries.com/brickpi/) or [GrovePi](https://www.dexterindustries.com/grovepi/) board if you wish to have support for either LEGO or Grove sensors, if you just want to make music without sensors then you don't need it
* Downloaded and unzipped BlockyTalky image. You have several different images to choose from depending on your hardware and programming needs. 
  * BrickPi + BlockyTalky
    * The "synth" image supports composing and playing music, but no support for communicating with sensors. Download synths image [here](https://goo.gl/y04KK0)  
    * The "sensors" image supports sensor communication but not playing music. Download sensors image [here](https://goo.gl/z2uPt3)  
    * The "hybrid" image supports both music and sensors. Download hybrid image [here](https://goo.gl/70Ys9B)  
  * GrovePi + BlockyTalky
    * Download image [here](https://drive.google.com/file/d/0B9_6eGUCtKeqbVZvSzVJUDB3YTQ/view?usp=sharing)

If you only own one raspberry pi and would like to experiment with both music and sensors, then the hybrid might be for you. If you own multiple raspberry pis and want to experiment with networking then mixing and matching the images is your best bet!


## 2. Installation
* Install Etcher, an OS image flasher available for Linux, Windows, and OSX http://www.etcher.io/
* Pop SD card out of the pi and insert into your computer using a microSD card reader
* Run Etcher
* For step 1, select the BlockyTalky img file you downloaded earlier
* For step 2, select the Pi SD card
* Flash it! (This will take a few minutes)
* Safely eject SD Card when done  
* Insert SD Card into the pi and insert your USB WiFi adapter into a free USB port on the pi

## 3. Getting Connected

####Getting on the same network as the Pi
* If the above steps were successful, when the Pi is booted up a network named "CoderConfig" should show up on your list of available networks 
* Connect to the CoderConfig wifi  
* Go to Network Preferences and find the IP address of your device (ex. 192.168.27.22) 
* Open a web browser 
* Replace the last digits of the IP address you copied with a 1 (for example if the IP was 192.168.27.22, use 192.168.27.1)
* Type the new IP address in your browser bar
* The BlockyTalky web interface should appear

####Changing the Pi's default WiFi network
At this point we can only use BlockyTalky in our browser when we are connected to the CoderConfig wifi network, but we can change this so that we can use BlockyTalky with ANY available WiFi network (however, networks that use login portals through a browser will not work).

* If the steps above worked, then you'll see the BlockyTalky web page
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

####Renaming your Pi (Optional)
* insert the SD into your computer, and edit the file `/coder_settings/hostname.txt`
* update it with the name you'd like to name the device (ex. "bubbles")
* Now, once the Pi finishes booting up, instead of pointing your browser to http://coder/ you will now be able to replace coder with whatever you updated the hostname to (ex. http://bubbles/)

## 4. Writing your first BlockyTalky program
####BlockyTalky Jargon
Here's a few terms you should know before we continue:  

**Blocks** - pieces that connect to each other to create code  
**Drawer** - contains different kinds of blocks  
**Workspace** - the main work area where you drag the blocks and create programs  
**BTU** - stands for BlockyTalky Unit  
**Motif** - a musical construct  
**Cue** - trigger a motif    
  
####Making your first sounds
On the lefthand side you will see a menu bar with options like "Time", "BT Messaging", "Music", etc. This is where you will find all of the blocks to use to build your BlockyTalky program.  

#####Motif blocks
Click on the "Music" drawer and select "Motifs", find the "create motif "block. Drag it into your workspace.  
![](http://i.imgur.com/f3tZJCU.png)  
  
A BlockyTalky motif is a sequence of musical commands. With them you can create melodies, bass lines, drum tracks, etc using other Music blocks.  

  
#####Play blocks
Now, go to the "Motifs" drawer again and find the "play ___ for ___ beats" block.  
![](http://i.imgur.com/NBrh8Kn.png)  
A play block can take a few different types of arguments. It is capable of understanding MIDI notes, pitches, and also our own finger number system. For example, each of the blocks below will produce the same sounds. The first one is using MIDI numbers, and in MIDI 60 is equivalent to middle C. The second example is using pitch notes, the default is middle octave (i.e. "C" is equivalent to "C4", but "C5" would be an octave higher). The last example is using a "play in key" block where the user selects what key they want to compose in. The user can then use the numbers 1-7, and each of those numbers will map to a particular note within the key.  
![](http://i.imgur.com/iLfVMU1.png) ![](http://i.imgur.com/VSBX4DD.png) ![](http://i.imgur.com/gBeskgA.png) 
  
#####Putting music blocks inside of motifs
Okay, now put a "play" block inside of your "create motif" block. You should end up with something like this  
![](http://i.imgur.com/YoPODN7.png)  
  
#####Event blocks
Now that we've created our first motif, we need a way to tell our program when to play it. Open the drawer labeled "Time" and drag the "When I start" block into your workspace. Now go back to the "Music" drawer and select "Actions", find the "cue motif" block and drag it into your "When I start" block. Your workspace should now look like this  
![](http://i.imgur.com/lfSrJms.png)
  
#####Make some noise!
Now you're ready to make some music! In the top menu bar click "Upload" and then "Run", you should hear your motif play.