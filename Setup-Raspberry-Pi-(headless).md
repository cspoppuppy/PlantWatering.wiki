# Prerequisite

Download Raspbian image from https://www.raspberrypi.org/downloads/raspbian/ (I use Raspbian Buster Lite zip version, BanelaEtcher can write from zip)

Download BanelaEtcher for writing image to micro SD from https://www.balena.io/etcher/

Micro SD: I use Samsung 32GB with adapter link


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
