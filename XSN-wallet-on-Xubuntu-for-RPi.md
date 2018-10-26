# Running XSN wallet on 64-bit Xubuntu for Raspberry Pi 3 B/B+

## Prerequisites
* A Raspberry Pi 3 Model B or B+
* An empty​ ​microSD card (≥ 32 GB strongly recommended)
* An empty USB flash drive (≥ 4 GB) for the Xubuntu installer (and possibly later as a [[Swap device|https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi#improve-swap-perfomance-with-usb-flash-drive-as-swap-device-recommended-if-compiling]])
* A PC to copy the 64-bit Xubuntu installer files to the USB flash drive

## Downloading and Writing the 64-bit Xubuntu installer
### Download the installer (xubuntu-18.04-arm64+raspi2.zip)
* Go to https://ubuntu-mate.community/t/aarch64-on-raspberry-pi-2-rev-1-2-3b-3b/16853 and click on the download link.
* Once downloaded, unzip the archive.
### Copy installer files to the USB flash drive
* Insert the USB flash drive into your PC.
* Quick Format the USB flash drive using **FAT32** File system.
* Copy the unzipped files from the installer (including the usually hidden ".disk" folder) to the USB flash drive.
* Eject the USB flash drive.

## Booting
* Begin with your Raspberry Pi powered off. 
* Remove the current (Raspbian or other) microSD card from the board, and store it somewhere safe.
* Next, insert the **empty** microSD card into the Raspberry Pi.
* Then, insert the USB flash drive (with the installer files) into the Raspberry Pi.
* Apply power.

## Installation
The installer works just like the Ubuntu installation media for "normal" computers.
* Select your language and click on `Install Ubuntu`.
* Select your keyboard layout.
* Select `Normal installation` and enable both `Download updates` and `Install third-party software`.
* If you are not connected to the internet, you will be asked to select a wireless network, if available.
* Allocate drive space: select `Erase disk and install Ubuntu`
* Click on the `Install Now` button. A small panel will appear. Make sure that the ​microSD card (`mmcblk0`) has been selected as the storage for the installation. Click on `Continue`.
* Select your location.
* Enter your Login details: Name, Username, Password. Click on `Continue`.
* The installation begins. It may take some time.
* Once everything has been installed and configured, a small window will appear asking you to restart your machine. Click on `Restart Now`.

## Configuring Xubuntu
### Update Xubuntu
Open a Terminal Window and enter:
```
sudo apt update && sudo apt full-upgrade -y
```
### Install additional packages
Open a Terminal Window and enter:
```
sudo apt install ufw python virtualenv git unzip pv build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev
```
### Install BerkeleyDB 4.8
Open a Terminal Window and enter:
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
```
### Set up a firewall
Open a Terminal Window and enter:
```
sudo ufw allow ssh/tcp
sudo ufw limit ssh/tcp
sudo ufw allow 62583/tcp
sudo ufw logging on
sudo ufw enable
```
### Disable SSH root login (Optional)
Open a Terminal Window and enter:
```
sudo ​nano -w /etc/ssh/sshd_config
```
Navigate with the arrow keys to ​`PermitRootLogin`​ and change the `​yes`​ into a ​`no`​.  
Then remove the `​#`​ from the ​`MaxAuthTries` ​line:
```
PermitRootLogin no
MaxAuthTries 6
```
To save your modifications, press ​`ctrl+x​`, followed by ​`y`​, then ​`Enter`​.

### Improve Swap Perfomance with USB flash drive as Swap device (Recommended if compiling)
Xubuntu uses a swapfile on the system's root partition (at `/swapfile`).  
However, **if you use your Raspberry Pi 3 for memory-intensive tasks, such as large package compiles**, you may find that when configured in this manner swap paging slows your system significantly (as Raspberry Pi 3 only have 1 GiB of physical memory, and it is easy for the I/O to a single device to become congested).

To improve performance, you can set up a dedicated swap device on a different bus from your image's root filing system (rootfs). So, for example, if you have your image on a microSD card, you could set up a swap on USB flash drive.  
With this done, you can safely turn off your original rootfs swapfile (and delete it, to save space).

* Formatting your New Swap Device
  * Select a high quality USB flash drive to use as your dedicated swap device (this doesn't need to be very high capacity - 4GB is more than adequate for most RPi3 workloads).
  * Insert the stick into your RPi3, and determine its allocated device path, by using `lsblk`. The device path will be something like `/dev/sda`, `/dev/sdb` etc.
  * Open a terminal window, and issue:
> NB: Substitute the actual allocated device path of your USB flash drive (e.g., `/dev/sda`, `/dev/sdb` etc.) for `/dev/sdX` in the following command.  
> NB: What follows the `#` are explanations, do not enter them.
```
sudo fdisk /dev/sdX
> o               # create a new DOS partition table
> n               # then create a new partition
> p               # which is primary
> 1               # and is partition 1
> <Enter>         # use the default start sector
> <Enter>         # and default end sector, to fill the drive
> t               # change the partition type
> 82              # to "Linux swap"
> w               # then commit changes and exit
```
Once completed, issue:
> NB: substitute your actual target device's first partition path for `/dev/sdX1` in the following command. So, if you entered `/dev/sda` to fdisk in the previous step, use `/dev/sda1`; if you entered `/dev/sdb`, use `/dev/sdb1`.
```
sudo mkswap --label="fast-swap" /dev/sdX1
Setting up swapspace version 1, size = 14.9 GiB (16004411392 bytes)
LABEL=fast-swap, UUID=4095c55e-f703-460e-bf7a-df83c6a32452
```
The actual **UUID** you see output will be different from the one above, obviously. **Take a note of it**, as we'll use it shortly.

* Editing `/etc/fstab` to Reference the New Swap Partition

Next, we need to edit the `/etc/fstab` file, so it references the new swap partition. Before doing that, turn off the existing swapfile (the one at `/swapfile`):
```
sudo swapoff --verbose --all
```
Then, open `/etc/fstab` for editing:
```
sudo mousepad /etc/fstab &>/dev/null&
```
A mousepad editor window should open. Modify the line that currently reads:
```
/swapfile none swap sw 0 0
```
so that it now reads instead:
```
UUID=4095c55e-f703-460e-bf7a-df83c6a32452 none swap sw 0 0
```
> NB: substitute the UUID value of 4095c55e-f703-460e-bf7a-df83c6a32452, with that printed (on your system) by mkswap earlier, in the above command.

Leave the rest of the file as-is. Save, and exit mousepad.

Now, turn on the new swap to check it works:
```
sudo swapon --all --verbose
swapon: /dev/sda1: found signature [pagesize=4096, signature=swap]
swapon: /dev/sda1: pagesize=4096, swapsize=16004415488, devsize=16004415488
swapon /dev/sda1
```
The output you see will differ from the above, obviously, but the important thing is to check that a swap signature is found, and that the mapped path (here, `/dev/sda1`) matches the one you passed to mkswap earlier.

Assuming that works (and that only your new swap partition was reported), delete the old swapfile to save space:
```
sudo rm -v /swapfile
```
* Testing and Use

With your swap device set up, you should now reboot your RPi3, to ensure that it is properly activated (via `/etc/fstab`) at startup.

To do so, once your RPi3 comes back up, open a terminal window and issue:
```
readlink --canonicalize /dev/disk/by-uuid/4095c55e-f703-460e-bf7a-df83c6a32452
/dev/sda1
cat /proc/swaps
Filename    Type        Size       Used  Priority
/dev/sda1   partition   15629308   0     -2
```
> NB: substitute the UUID value of 4095c55e-f703-460e-bf7a-df83c6a32452, with that printed (on your system) by mkswap earlier, in the above command.

Again, your output will likely differ from the above, but the important thing to check is that the partition filename listed by `/proc/swaps` matches that output by the readlink command.

## To compile, or not to compile, that is the question
> ### Disclaimer about binaries
> As a general rule, I advice you to always compile binaries yourself, especially in crypto.  
> But if you want to **test** the XSN wallet on Raspberry Pi without waiting hours of compiling, I provide you the binaries.  
> I compiled these binaries on my Raspberry Pi 3 Model B+, from the source code available on the official XSN Git:
> https://github.com/X9Developers/XSN/releases  
> These binaries are provided "as is", without warranty of any kind. I do not assume any liability.

* If you don’t want to compile, feel free to ​download my binaries​:
```
wget https://github.com/hermesesus/XSN/releases/download/v1.0.16/xsn-1.0.16-xubuntu-on-rpi3-64bit.tar.gz
```
then ​skip to the [[GUI or HEADLESS|https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi#gui-or-headless]] chapter.
 
* If you want to compile the wallet yourself, go to the [[Compiling Wallet|https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi#compiling-wallet]] chapter.
> **Caution: Compiling the wallet may take several hours!**

## Compiling Wallet 
### Download Wallet Source Code
```
​wget https://github.com/X9Developers/XSN/archive/v1.0.16.tar.gz
```
### Extract tar.gz file
```
tar xfvz v1.0.16.tar.gz
``` 
### Build
```
cd ~/XSN-1.0.16/
./autogen.sh
```
C++ compilers are memory-hungry. It is recommended to have at least 1.5 GB of memory available when compiling XSN Core.  
As the Raspberry Pi 3 has only 1 GB of memory, I **highly recommend** you to use an [[USB flash drive as Swap device|https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi#improve-swap-perfomance-with-usb-flash-drive-as-swap-device-recommended-if-compiling]].
```
./configure --disable-tests --disable-bench
```
Once done, enter:
```
make
```
Compiling may take several hours. Once finished, you will find:
* `​xsnd`​ and `​xsn-cli` binaries in `~/XSN-1.0.16/src/` folder.
* `xsn-qt` binary in `~/XSN-1.0.16/src/qt/` folder.

You can strip ​`xsnd​`, ​`xsn-cli` and `xsn-qt` ​files to reduce their size:
```
​cd ~/XSN-1.0.16/src/
​strip xsnd && strip xsn-cli
​cd ~/XSN-1.0.16/src/qt/
​strip xsn-qt
cd ~
```
## GUI or HEADLESS?
According to your needs, choose between using:
* [[GUI wallet|https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi#configure-and-start-gui-wallet]]
* [[HEADLESS wallet|https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi#configure-and-start-headless-wallet]]

## Configure and Start GUI Wallet
### If you compiled the wallet yourself, do the following:
```
mkdir ~/xsn-1.0.16/
mkdir ~/xsn-1.0.16/bin/
​cp ~/XSN-1.0.16/src/qt/xsn-qt ~/xsn-1.0.16/bin/
```
### If you downloaded my binaries, enter:
```
​tar xzvf xsn-1.0.16-xubuntu-on-rpi3-64bit.tar.gz
```
### In both cases, continue as follows:
```
sudo chmod 777 ~/xsn-1.0.16/bin/xsn*
```
* Download and unzip the bootstrap:
```
wget https://github.com/X9Developers/XSN/releases/download/v1.0.13/bootstrap.dat.zip
​mkdir ~/.xsncore/
unzip bootstrap.dat.zip -d ~/.xsncore
```
* Run your GUI wallet:
```
~/xsn-1.0.16/bin/xsn-qt
```
Let your wallet sync (it may take some time).

**Congratulations! Your Raspberry Pi 3 runs a GUI XSN wallet!**

## Configure and Start HEADLESS Wallet
### If you compiled the wallet yourself, do the following:
```
​mkdir ~/.xsncore/
​cp ~/XSN-1.0.16/src/xsnd ~/.xsncore/
​cp ~/XSN-1.0.16/src/xsn-cli ~/.xsncore/
```
### If you downloaded my binaries, enter:
```
​mkdir ~/.xsncore/
tar xzvf xsn-1.0.16-xubuntu-on-rpi3-64bit.tar.gz
​cp ~/xsn-1.0.16/bin/xsnd ~/.xsncore/
​cp ~/xsn-1.0.16/bin/xsn-cli ~/.xsncore/
```
### In both cases, continue as follows:
```
sudo chmod 777 ~/.xsncore/xsn*
nano ~/.xsncore/xsn.conf
```
* Enter the following lines:
```
rpcuser=XXXXXXXXXXXXX
rpcpassword=XXXXXXXXXXXXXXXXXXXXXXXXXXXX
rpcallowip=127.0.0.1
listen=1
server=1
daemon=1
maxconnections=24
shrinkdebugfile=1
logtimestamps=1
```
Replace the fields marked with ​XXXXXXX​ as follows:
  * **rpcuser**​: enter any string of numbers or letters, no special characters allowed (random values this will grant better security)
  * **rpcpassword​**: enter any string of numbers or letters, no special characters allowed (random values this will grant better security)

To save your modifications, press `ctrl+x`, followed by `y`, then `Enter`

* Download and unzip the bootstrap:
```
​wget https://github.com/X9Developers/XSN/releases/download/v1.0.13/bootstrap.dat.zip
​unzip bootstrap.dat.zip -d ~/.xsncore
```
* Run your headless wallet:
```
~/.xsncore/xsnd
```
Let your wallet sync (it may take some time).

* You can check if the wallet is synced:
```
~/.xsncore/xsn-cli getblockchaininfo
```
Blocks should equal headers.

* You can check "AssetID":
```
​~/.xsncore/xsn-cli mnsync status
```
You should get "AssetID": 999.

**Congratulations! Your Raspberry Pi 3 runs a headless XSN wallet!**  
**You can now [set up your Raspberry Pi 3 to be your own TPoS merchant](https://github.com/hermesesus/XSN/wiki/Be-your-own-TPoS-merchant-using-your-RPi)!** 