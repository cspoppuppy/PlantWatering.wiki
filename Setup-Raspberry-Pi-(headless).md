## Prerequisite

Download Raspbian image from [link](https://www.raspberrypi.org/downloads/raspbian/) (I used Raspbian Buster Lite zip version, BanelaEtcher can write from zip)

Download BanelaEtcher for writing image to micro SD from [link](https://www.balena.io/etcher/)

Micro SD (Samsung 32GB with adapter) [link](https://www.amazon.co.uk/Samsung-32GB-Memory-Micro-Adapter/dp/B06XFSZGCC/ref=asc_df_B06XFSZGCC/?tag=googshopuk-21&linkCode=df0&hvadid=311159021512&hvpos=1o6&hvnetw=g&hvrand=10128662894325662004&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9045957&hvtargid=pla-319248166017&psc=1)


## Install tools in your PC:

[Putty (access Raspberry Pi headless using SSH)](https://www.putty.org/)

[Bonjour](https://support.apple.com/kb/DL999?locale=en_GB)

[Notepad++](https://notepad-plus-plus.org/downloads/)


## Steps

### Install operating system
	
1. Plug SD card into computer (Win 10), use BanelaEtcher write Raspbian to micro SD

2. Open micro SD, edit/add below files:
   * Open config.txt in Notepad++, at the end, type "dtoverlay=dwc2"
   * Open cmdline.txt in Notepad++, after "rootwait" (near the end), insert " modules-load=dwc2,g_ether"
   * Create new Text Document (right click -> New), rename as "ssh" and remove ".txt" file extension

3. Eject SD card, plug into Raspberry Pi Zero w, connect the micro USB  to computer using USB cable (non-OTG)
	
### Access Pi

**Login**
1. Open Putty, enter Host Name "pi@raspberrypi.local", click button Open

2. It will ask password for the pi, type "raspberry" + Enter

3. Optional: for better practice, change password by type "passwd"+Enter, and follow the steps
	
**Connect to wifi**

Type "sudo raspi-config" -> select Network Options -> Wifi, and follow the steps
	
**Update system and drive**

Run following command:
"sudo apt update"
"sudo apt upgrade"
"sudo rpi-update"

