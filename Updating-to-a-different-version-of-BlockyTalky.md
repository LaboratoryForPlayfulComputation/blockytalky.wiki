Power up your Raspberry Pi and make sure you are connected to its default network (usually LPC).
In this example my device will be named "Borpo", replace "Borpo" with the name of your device.

### You will need
1. The version of BlockyTalky you'd like to update to, most up to date version is [here](https://github.com/LaboratoryForPlayfulComputation/blockytalky/releases). (download the .tar.gz file)
2. A script of commands to update the pi found [here](https://drive.google.com/open?id=0B9_6eGUCtKeqZXVSeWg1T2lQelE). 

### Copying your files to the pi
1. If the files you downloaded above are in your Downloads folder do `cd ~/Downloads` otherwise find the right directory they are in and `cd` to there
2. `scp blockytalky.tar.gz pi@borpo:~` (you may need to do pi@borpo.local or pi@borpo.lpc, pw: Letmein!)
3. `scp update_hybrid.sh pi@borpo:~` (this will be the script you use to update the pi)

### Connecting to your pi  
1. `ssh pi@borpo` (you may need to do pi@borpo.local or pi@borpo.lpc, pw: Letmein!)
2. `cd`
3. `chmod +x update_hybrid.sh`
4. `sudo ./update_hybrid.sh`
5. Once the script is finished, run `sudo reboot`