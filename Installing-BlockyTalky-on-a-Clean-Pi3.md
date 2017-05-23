2 options:
  * Re-image your Pi's SD card (must be >= 8GB card) with the latest image of BlockyTalky for Pi3
      * image here
      * instructions here
  * Start from a blank Raspbian Lite OS image which can be downloaded here 

### Setting up BlockyTalky on a Pi3 (from scratch)

#### Get connected
  * enable ssh by adding a file named "ssh" to the boot partition of the flashed SD card
  * connect to router via ethernet
  * ssh pi@raspberrypi.local (password = raspberry)
  * run passwd command and change password to "Letmein!"
  * expand filesystem
  * change hostname
  * edit file /etc/wpa_supplicant/wpa_supplicant.conf
`
	country=US
	ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
	update_config=1

	network={
	    ssid="LPC"
	    psk="Letmein!"
	}
`
  * insert USB wifi dongle & unplug ethernet cable
  * reboot pi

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
  * run the following commands on the pi
      * `scp blockytalky.tar.gz pi@name.local:~`
      * `scp update.sh pi@name.local:~`
      * `ssh pi@name.local`
      * `sudo chmod +x update.sh`
      * `sudo ./update.sh`

#### Starting BlockyTalky on boot
  * run the following commands on the pi
      * `sudo crontab -e`
      * add the line `/opt/blockytalky/bin/blockytalky start &`