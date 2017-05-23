For instructions for installing BlockyTalky on a Pi3 go [here](https://github.com/LaboratoryForPlayfulComputation/blockytalky/wiki/Installing-BlockyTalky-on-a-Clean-Pi3).

# Quick Install
Checklist:
- Install Latest BlockyTalky release and run on boot
- BrickPi and GrovePi setup
- SonicPi run on start and boot in GUI Modified

### Install (or Upgrade) Latest BlockyTalky release and run on boot

<pre>
mkdir /opt/blockytalky
cd /opt/blockytalky
# wget or curl the latest release, replace the version #
# https://github.com/tufts-LPC/blockytalky_elixir/releases/latest
sudo wget https://github.com/tufts-LPC/blockytalky_elixir/releases/download/v#.#.#/blockytalky.tar.gz
sudo tar xvfz blockytalky.tar.gz
# edit the config to enable / disable music and specific hardware, change url.host
sudo nano running-config/blockytalky.conf
# add: /opt/blockytalky/bin/blockytalky start
sudo nano /etc/rc.local
</pre>

### BrickPi and GrovePi Setup
From your home or some other directory:
<pre>
git clone https://github.com/DexterInd/BrickPi_Python
cd BrickPi_Python
sudo apt-get install python-setuptools
sudo python setup.py install
</pre>

Edit `/boot/config.txt` and uncomment the line: `dtparam=i2c_arm=on`

### SonicPi run on start and boot in GUI Modified

Edit `/etc/xdg/lxsession/LXDE-pi/autostart` and add the line `@sonic-pi`

Run `sudo raspi-config` and enable boot to desktop GUI mode.
