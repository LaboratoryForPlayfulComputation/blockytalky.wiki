2 options:
  * Re-image your Pi's SD card (must be >= 8GB card) with the latest image of BlockyTalky for Pi3
      * image [here](https://drive.google.com/file/d/0B9_6eGUCtKeqNm55amFQYV9Ca00/view?usp=sharing)
  * Start from scratch

### Setting up BlockyTalky on a Pi3 from scratch

#### Download the following
  * Go [here](https://github.com/LaboratoryForPlayfulComputation/blockytalky/releases) to download the tarball of the version of BlockyTalky you'd like to use 
  * This [script](https://drive.google.com/file/d/0B9_6eGUCtKeqZGdZMEMyMnE5LVk/view?usp=sharing) that will help with installing BlockyTalky later on

#### Get the Raspbian Jessie Lite OS
  * Download the image [here](https://www.raspberrypi.org/downloads/raspbian/) and then flash your Pi's SD card

#### Get connected
  * enable ssh on the Pi
      * the newest version of Raspbian Lite has ssh disabled by default
      * this can be fixed by simply creating an empty file named `ssh` in the boot partition of the flashed SD card
      * just insert the Pi's SD card into your computer to do this
  * connect Pi to router
  * open terminal
  * run `ssh pi@raspberrypi.local` (password = raspberry)
  * run `passwd` and change password to "Letmein!"
  * run `sudo raspi-config` and select the option expand filesystem
  * run `sudo raspi-config` and select change hostname, rename the pi to whatever you want
  * run `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf` and modify it to have the following:  
	```country=US  
	ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev  
	update_config=1  
  
	network={  
	    ssid="LPC"  
	    psk="Letmein!"  
	}```
  * insert USB wifi dongle & unplug ethernet cable (Pi3 has onboard wifi but currently these instructions do not allow you to use it)
  * reboot pi with `sudo reboot`

#### Installing GrovePi
  * connect GrovePi shield to pi
  * ssh into the Pi, `ssh pi@<whatever_you_named_your_pi_earlier>.local` (password: "Letmein!")
  * run the following commands on the pi
      * `sudo apt-get install git`
      * `mkdir ~/Desktop; cd ~/Desktop`
      * `sudo git clone https://github.com/DexterInd/GrovePi`
      * `cd ~/Desktop/GrovePi/Script`
      * `sudo chmod +x install.sh`
      * `sudo ./install.sh`
  * edit `/boot/config.txt` and uncomment the line: `dtparam=i2c_arm=on`
  * run `exit`

#### Installing BlockyTalky
  * first you need to get a BlockyTalky release onto the Pi
      * open terminal on your computer and `cd` into the directory of where you downloaded the blockytalky.tar.gz file earlier
      * run `scp blockytalky.tar.gz pi@<whatever_you_named_your_pi_earlier>.local:~`
      * `cd` into the directory of where you downloaded the update_sensor_unit.sh file earlier
      * run `scp update_sensor_unit.sh pi@<whatever_you_named_your_pi_earlier>.local:~`
  * ssh into the pi, `ssh pi@<whatever_you_named_your_pi_earlier>.local` (password: "Letmein!")
  * run the following commands on the pi
      * `sudo chmod +x update_sensor_unit.sh`
      * `sudo ./update_sensor_unit.sh`

#### Starting BlockyTalky on boot
  * run the following commands on the pi
      * `sudo crontab -e`
      * add the line `/opt/blockytalky/bin/blockytalky start &`
  * run `sudo reboot`
  * After about a minute if you are connected to the same wifi as the Pi then you should be able to type `<whatever_you_named_your_pi_earlier>.local/` into your browser and the BlockyTalky interface should appear