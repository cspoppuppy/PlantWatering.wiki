# Prerequisite

Download Raspbian image from [link](https://www.raspberrypi.org/downloads/raspbian/) (I use Raspbian Buster Lite zip version, BanelaEtcher can write from zip)

Download BanelaEtcher for writing image to micro SD from [link](https://www.balena.io/etcher/)

Micro SD: I use Samsung 32GB with adapter [link](https://www.amazon.co.uk/Samsung-32GB-Memory-Micro-Adapter/dp/B06XFSZGCC/ref=asc_df_B06XFSZGCC/?tag=googshopuk-21&linkCode=df0&hvadid=311159021512&hvpos=1o6&hvnetw=g&hvrand=10128662894325662004&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9045957&hvtargid=pla-319248166017&psc=1)


# Install tools in your PC:

[Putty (access Raspberry Pi headless using SSH)](https://www.putty.org/)

[Bonjour](https://support.apple.com/kb/DL999?locale=en_GB)

[Notepad++](https://notepad-plus-plus.org/downloads/)


# Steps

	1. Install operating system
	
	• Plug SD card into computer (Win 10), use BanelaEtcher write Raspbian to micro SD
	• Open micro SD, edit/add below files:
		○ Open config.txt in Notepad++, at the end, type "dtoverlay=dwc2"
		○ Open cmdline.txt in Notepad++, after "rootwait" (near the end), insert " modules-load=dwc2,g_ether"
		○ Create new Text Document (right click -> New), rename as "ssh" and remove ".txt" file extension
	• Eject SD card, plug into Raspberry Pi Zero w, connect the micro USB  to computer using USB cable
	
	2. Access Pi
	
	Putty
	
	Login
# 	
# 	Setup wifi
# 	
# 	Update & upgrade
