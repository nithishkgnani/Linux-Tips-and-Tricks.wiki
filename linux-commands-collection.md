


## Terminal commands for general information 

* Check os version in Linux  
`cat /etc/os-release`
* Find Linux kernel version  
`uname -r`


## Terminal commands for simple tasks

* To make files like .bin file into executable.  
`chmod +x filename.extention`  
Then you can run it using ./filename.bin




## Solutions 
* Ubuntu update error: "waiting for unattended-upgr to exit"
  1. Stop the automatic updater  
  `sudo dpkg-reconfigure -plow unattended-upgrades`  
  At the first prompt, choose not to download and install updates.  
  Do a reboot.
  2. Make sure any packages in an unclean state are installed correctly.  
  `sudo dpkg --configure -a`
  3. Get your system up-top-date.  
  `sudo apt update && sudo apt -f install && sudo apt full-upgrade`
  4. Turn the automatic updater back on, now that the blockage is cleared.  
  `sudo dpkg-reconfigure -plow unattended-upgrades`  
      Select the package unattended-upgrades again.  
[Source](https://unix.stackexchange.com/questions/374748/ubuntu-update-error-waiting-for-unattended-upgr-to-exit) 

* 