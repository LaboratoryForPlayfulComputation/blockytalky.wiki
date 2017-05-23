2 options:
  * Re-image your Pi's SD card (must be >= 8GB card) with the latest image of BlockyTalky for Pi3
      * image here
      * instructions here
  * Start from a blank Raspbian Lite OS image which can be downloaded here 

### Setting up BlockyTalky on a Pi3 (from scratch)

#### Get connected
  * enable ssh on the Pi
      * the newest version of Raspbian Lite has ssh disabled by default
      * this can be fixed by simply creating an empty file named `ssh` in the boot partition of the flashed SD card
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
  * run the following commands on the pi
      * `sudo apt-get install git`
      * `mkdir ~/Desktop; cd ~/Desktop`
      * `sudo git clone https://github.com/DexterInd/GrovePi`
      * `cd ~/Desktop/GrovePi/Script`
      * `sudo chmod +x install.sh`
      * `sudo ./install.sh`

#### Installing BlockyTalky
  * first you need to get a BlockyTalky release onto the Pi
      * open terminal on your computer
      * run `scp blockytalky.tar.gz pi@<whatever_you_named_your_pi_earlier>.local:~`
      * run `scp update_sensor_unit.sh pi@<whatever_you_named_your_pi_earlier>.local:~`
  * ssh into the pi, `ssh pi@<whatever_you_named_your_pi_earlier>.local` (password: "Letmein!")
  * run the following commands on the pi
      * `scp blockytalky.tar.gz pi@name.local:~`
      * `scp update.sh pi@name.local:~`
      * `ssh pi@name.local`
      * `sudo chmod +x update_sensor_unit.sh`
      * `sudo ./update_sensor_unit.sh`

#### Starting BlockyTalky on boot
  * run the following commands on the pi
      * `sudo crontab -e`
      * add the line `/opt/blockytalky/bin/blockytalky start &`