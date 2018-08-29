# Running XSN headless wallet on 64-bit Gentoo for Raspberry Pi 3 B/B+

> ## Acknowledgement
> The first part of this guide (Gentoo installation) is based on [Sakaki's gentoo-on-rpi3-64bit README](https://github.com/sakaki-/gentoo-on-rpi3-64bit#gentoo-on-rpi3-64bit) and on [Sakaki's gentoo-on-rpi3-64bit WIKI](https://github.com/sakaki-/gentoo-on-rpi3-64bit/wiki), with modifications.

## Prerequisites
* A Raspberry Pi 3 Model B or B+
* An empty​ ​microSD card (32GB strongly recommended)
* A PC to decompress the 64-bit Gentoo image and write it to the microSD card
* (Optional) An empty USB stick to use as a Swap device

## Downloading and Writing the 64-bit Gentoo Image
### Download the latest image (genpi64.img.xz)
https://github.com/sakaki-/gentoo-on-rpi3-64bit/releases
### Write image to the SD card
You will need to use an image writing tool to install the image you have downloaded on your SD card.

[Etcher](​https://etcher.io/) is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users.

To write your image with Etcher:
* Download [Etcher](​https://etcher.io/) and install it.
* Connect an SD card reader with the SD card inside.
* Open Etcher and select from your hard drive the ​genpi64.img.xz​ file you wish to write to the SD card.
* Select the SD card you wish to write your image to.
* Review your selections and click 'Flash!' to begin writing data to the SD card.

Booting 
1. Begin with your Raspberry Pi powered off. Remove the current (Raspbian or other) microSD card from the board, and store it somewhere safe. 
2. Next, insert the Gentoo microSD card into the Raspberry Pi. Apply power. 

Configuring Gentoo 
1. Change passwords 
The initial root password on the image is ​raspberrypi64
The password for demouser (“Demo User”) is also ​raspberrypi64
When logged in as demouser, it is sensible to change the password (from raspberrypi64) and root's password (also from raspberrypi64).
Open a ​terminal window​ and do this now:
```
demouser@pi64 ~ $ ​passwd
Changing password for demouser.
(current) UNIX password: ​<type raspberrypi64 and press Enter>
New password: ​<type your desired password, and press Enter>
Retype new password: ​<type the desired password again, and press Enter>
passwd: password updated successfully
demouser@pi64 ~ $ ​su
Password: ​<type raspberrypi64 and press Enter, to become root>
pi64 ~ # ​passwd
New password: ​<type your desired password for root, and press Enter>
Retype new password: ​<type the desired root password again, and press Enter>
passwd: password updated successfully
pi64 ~ # ​exit
demouser@pi64 ~ $
```
