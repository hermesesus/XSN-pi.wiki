# Running XSN headless wallet on 64-bit Gentoo for Raspberry Pi 3 B/B+

> ## Acknowledgement
> The first part of this guide (Gentoo installation) is based on [Sakaki's gentoo-on-rpi3-64bit README](https://github.com/sakaki-/gentoo-on-rpi3-64bit#gentoo-on-rpi3-64bit) and on [Sakaki's gentoo-on-rpi3-64bit WIKI](https://github.com/sakaki-/gentoo-on-rpi3-64bit/wiki), with modifications.

## Prerequisites
* A Raspberry Pi 3 Model B or B+
* An empty​ ​microSD card (≥ 32 GB strongly recommended)
* A PC to decompress the 64-bit Gentoo image and write it to the microSD card
* (Optional) An empty USB flash drive (≥ 4 GB) to use as a Swap device

## Downloading and Writing the 64-bit Gentoo Image
### Download the latest image (genpi64.img.xz)
https://github.com/sakaki-/gentoo-on-rpi3-64bit/releases
### Write image to the SD card
You will need to use an image writing tool to install the image you have downloaded on your SD card.  
Etcher (​https://etcher.io/) is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users.

To write your image with Etcher:
* Download Etcher and install it.
* Connect an SD card reader with the SD card inside.
* Open Etcher and select from your hard drive the ​genpi64.img.xz​ file you wish to write to the SD card.
* Select the SD card you wish to write your image to.
* Review your selections and click 'Flash!' to begin writing data to the SD card.

## Booting
* Begin with your Raspberry Pi powered off. 
* Remove the current (Raspbian or other) microSD card from the board, and store it somewhere safe.
* Next, insert the Gentoo microSD card into the Raspberry Pi.
* Apply power.

## Configuring Gentoo
### Change passwords (Mandatory)
The initial root password on the image is ​`raspberrypi64`  
The password for demouser (“Demo User”) is also ​`raspberrypi64`

When logged in as demouser, it is sensible to change the password and root's password.  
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

### Create your own account (Optional)
If you want to create your own account, you can do so easily.  
Open a terminal, su to root, then issue (adapting with your own details):
```
demouser@pi64 ~ $ ​su
Password: ​<type your root password and press Enter, to become root>
pi64 ~ # ​useradd --create-home --groups "adm,disk,lp,wheel,audio,video,cdrom,usb,users,plugdev,portage" --shell /bin/bash <type your new username>
pi64 ~ # ​passwd <type your new username>
New password: ​<type your desired password for the new user, and press Enter>
Retype new password: ​<type the desired password again, and press Enter>
passwd: password updated successfully
```
You can then log out of demouser, and log into your new account, using the username and password just set up.  
Then, once logged in, you can delete the demouser account if you like.  
Open a terminal, su to root, then:
```
pi64 ~ # ​userdel --remove demouser
```
Also, if you want your new user to be automatically logged in on boot (as demouser was), substitute your new username for demouser in the file `/etc/lightdm/lightdm.conf.d/50-autologin-demouser.conf​` (and if you do not want auto-login, this file may safely be deleted).

### Disable auto-update (Optional)
Next, ensure that your system will not auto-update (since this can cause high system load at an unpredictable moment).  
Log in as root, then do:
```
pi64 ~ # ​echo "dev-embedded/rpi3-64bit-meta -weekly-genup" > /etc/portage/package.use/rpi3-64bit-meta
pi64 ~ # ​emerge -v rpi3-64bit-meta
```

### Disable SSH root login (Optional)
Log in as root, then enter:
```
pi64 ~ # ​nano -w /etc/ssh/sshd_config
```
Navigate with the arrow keys to ​`PermitRootLogin`​ and change the `​yes`​ into a ​`no`​.  
Then remove the `​#`​ from the ​`MaxAuthTries` ​line:
```
PermitRootLogin no
MaxAuthTries 6
```
To save your modifications, press ​`ctrl+x​`, followed by ​`y`​, then ​`Enter`​.

### Set up a firewall (Recommended)
It is ​**highly recommended​** to set up a firewall since your Raspberry Pi is going to be permanently exposed to Internet.
* Install iptables (as root):
```
pi64 ~ #​ emerge --ask --quiet net-firewall/iptables
```
* First save a blank firewall rule set and start the firewall:
```
pi64 ~ #​ rc-service iptables save
pi64 ~ #​ rc-service iptables start
```
* Start firewall on boot:
```
pi64 ~ # ​rc-update add iptables default
```
* Create firewall rules:
```
pi64 ~ # ​nano -w ~/firewall
```
* Paste the following lines:
```
#!/bin/bash
# setup basic IPv4 firewall

# flush any pre-existing setup
iptables -F
iptables -X
iptables -Z
for TBL in nat mangle raw; do
    iptables -F -t "${TBL}"
done

# setup default stance (drop input and forward, accept output)
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# override default stance for certain permitted inputs
# loopback
iptables -A INPUT -i lo -j ACCEPT
# replies on existing connections
iptables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
# ssh
iptables -A INPUT -p tcp -m tcp --dport ssh -j ACCEPT
# XSN wallet (open tcp on port 62583)
iptables -A INPUT -p tcp -m tcp --dport 62583 -j ACCEPT

# END OF SCRIPT
```
To save your modifications, press ​`ctrl+x`​, followed by `​y`​, then ​`Enter`
* After saving your desired firewall rules, make the file executable:
```
pi64 ~ # ​chmod +x ~/firewall
```
* Launch it to load your firewall rules into iptables:
```
pi64 ~ # ​~/firewall
```
* Save your iptables so they are available the next time iptables service is loaded:
```
pi64 ~ # ​/etc/init.d/iptables save
```
* Start the firewall and make it start on boot:
```
pi64 ~ # ​rc-service iptables start
pi64 ~ # ​rc-update add iptables boot
```
* Show firewall rules:
```
pi64 ~ # ​iptables -L -n -v
```
### Improve Swap Perfomance with USB flash drive as Swap device (Recommended if compiling)
As shipped, the gentoo-on-rpi3-64bit image utilizes, for convenience, a small swapfile (512 MiB) on the system's root partition (at `/var/cache/swap/swap1`).  
However, **if you use your Raspberry Pi 3 for memory-intensive tasks, such as large package compiles**, you may find that when configured in this manner swap paging slows your system significantly (as Raspberry Pi 3 only have 1 GiB of physical memory, and it is easy for the I/O to a single device to become congested).

To improve performance, you can set up a dedicated swap device on a different bus from your image's root filing system (rootfs). So, for example, if you have your image on a microSD card, you could set up a swap on USB flash drive.  
With this done, you can safely turn off your original rootfs swapfile (and delete it, to save space).

* Formatting your New Swap Device
  * Select a high quality USB flash drive to use as your dedicated swap device (this doesn't need to be very high capacity - 4GB is more than adequate for most RPi3 workloads).
  * Insert the stick into your RPi3, and determine its allocated device path, by using `lsblk`. The device path will be something like `/dev/sda`, `/dev/sdb` etc.
  * Open a terminal window, su to root, and issue:
> NB: Substitute the actual allocated device path of your USB flash drive (e.g., `/dev/sda`, `/dev/sdb` etc.) for `/dev/sdX` in the following command.  
> NB: What follows the `#` are explanations, do not enter them.
```
pi64 ~ # fdisk /dev/sdX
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
Once completed, issue (as root):
> NB: substitute your actual target device's first partition path for `/dev/sdX1` in the following command. So, if you entered `/dev/sda` to fdisk in the previous step, use `/dev/sda1`; if you entered `/dev/sdb`, use `/dev/sdb1`.
```
pi64 ~ # mkswap --label="fast-swap" /dev/sdX1
Setting up swapspace version 1, size = 14.9 GiB (16004411392 bytes)
LABEL=fast-swap, UUID=4095c55e-f703-460e-bf7a-df83c6a32452
```
The actual **UUID** you see output will be different from the one above, obviously. **Take a note of it**, as we'll use it shortly.

* Editing `/etc/fstab` to Reference the New Swap Partition

Next, we need to edit the `/etc/fstab` file, so it references the new swap partition. Before doing that, turn off (as root) the existing swapfile (the one at `/var/cache/swaps/swap1`):
```
pi64 ~ # swapoff --verbose --all
```
Then, open `/etc/fstab` for editing (as root):
```
pi64 ~ # mousepad /etc/fstab &>/dev/null&
```
A mousepad editor window should open (running as the root account). Modify the line that currently reads:
```
/var/cache/swap/swap1 none swap sw 0 0
```
so that it now reads instead:
```
UUID=4095c55e-f703-460e-bf7a-df83c6a32452 none swap sw 0 0
```
> NB: substitute the UUID value of 4095c55e-f703-460e-bf7a-df83c6a32452, with that printed (on your system) by mkswap earlier, in the above command.

Leave the rest of the file as-is. Save, and exit mousepad.

Now, turn on the new swap to check it works (as root):
```
pi64 ~ # swapon --all --verbose
swapon: /dev/sda1: found signature [pagesize=4096, signature=swap]
swapon: /dev/sda1: pagesize=4096, swapsize=16004415488, devsize=16004415488
swapon /dev/sda1
```
The output you see will differ from the above, obviously, but the important thing is to check that a swap signature is found, and that the mapped path (here, `/dev/sda1`) matches the one you passed to mkswap earlier.

Assuming that works (and that only your new swap partition was reported), delete the old swapfile to save space:
```
pi64 ~ # rm -v /var/cache/swap/swap1
```
* Testing and Use

With your swap device set up, you should now reboot your RPi3, to ensure that it is properly activated (via `/etc/fstab`) at startup.

To do so, once your RPi3 comes back up, open a terminal window and issue:
```
demouser@pi64 ~ $ readlink --canonicalize /dev/disk/by-uuid/4095c55e-f703-460e-bf7a-df83c6a32452
/dev/sda1
demouser@pi64 ~ $ cat /proc/swaps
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
pi64 ~ # ​exit
demouser@pi64 ~ $ ​wget https://github.com/hermesesus/XSN-pi/releases/download/v1.0.17/xsn-1.0.17-gentoo-on-rpi3-64bit.tar.gz
demouser@pi64 ~ $ ​tar xzvf xsn-1.0.17-gentoo-on-rpi3-64bit.tar.gz
```
then ​skip to the [[GUI or HEADLESS|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Gentoo-for-RPi#gui-or-headless]] chapter.
 
* If you want to compile the wallet yourself, go to the [[Compiling Wallet|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Gentoo-for-RPi#compiling-wallet]] chapter.
> **Caution: Compiling the wallet may take several hours!**

## Compiling Wallet 
### Update Gentoo

If you are going to compile the wallet from source code, you will need to update Gentoo using the ​`genup` ​script (you have to be logged as root). 
> **Caution: Updating Gentoo for the first time may take a few hours!**
```
pi64 ~ # ​genup
```
### Add dependencies

In order to build the wallet from source code, you will need to add a few dependencies (you have to be logged as root).
```
pi64 ~ # ​emerge --ask --quiet net-libs/miniupnpc sys-libs/db:4.8 media-gfx/qrencode dev-libs/univalue net-libs/zeromq
```
Once done, logout from root:
```
pi64 ~ # ​exit
demouser@pi64 ~ $
```
### Download Wallet Source Code
```
demouser@pi64 ~ $ git clone https://github.com/X9Developers/XSN.git
```
### Build
```
demouser@pi64 ~ $ ​cd ~/XSN/
demouser@pi64 ~/XSN $ ​./autogen.sh
```
 
C++ compilers are memory-hungry. It is recommended to have at least 1.5 GB of memory available when compiling XSN Core.  
As the Raspberry Pi 3 has only 1 GB of memory, I **highly recommend** you to use an [[USB flash drive as Swap device|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Gentoo-for-RPi#improve-swap-perfomance-with-usb-flash-drive-as-swap-device-recommended-if-compiling]].
```
demouser@pi64 ~/XSN $ ​./configure --disable-tests --disable-bench
```
Once done, enter:
```
demouser@pi64 ~/XSN $ ​make
```
Compiling may take several hours. Once finished, you will find:
* `​xsnd`​ and `​xsn-cli` binaries in `~/XSN/src/` folder.
* `xsn-qt` binary in `~/XSN/src/qt/` folder.

You can strip ​`xsnd​`, ​`xsn-cli` and `xsn-qt` ​files to reduce their size:
```
demouser@pi64 ~/XSN $ ​cd ./src/
demouser@pi64 ~/XSN/src $ ​strip xsnd && strip xsn-cli
demouser@pi64 ~/XSN/src $ ​cd ~/XSN/src/qt/
demouser@pi64 ~/XSN/src/qt $ strip xsn-qt
demouser@pi64 ~/XSN/src/qt $ cd ~
demouser@pi64 ~ $
```
Move the built binaries:
```
demouser@pi64 ~ $ mkdir ~/xsn-1.0.17/
demouser@pi64 ~ $ mkdir ~/xsn-1.0.17/bin/
demouser@pi64 ~ $ ​cp ~/XSN/src/xsnd ~/xsn-1.0.17/bin/
demouser@pi64 ~ $ ​cp ~/XSN/src/xsn-cli ~/xsn-1.0.17/bin/
demouser@pi64 ~ $​ cp ~/XSN/src/qt/xsn-qt ~/xsn-1.0.17/bin/
```

## GUI or HEADLESS?
According to your needs, choose between using:
* [[GUI wallet|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Gentoo-for-RPi#configure-and-start-gui-wallet]]
* [[HEADLESS wallet|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Gentoo-for-RPi#configure-and-start-headless-wallet]]

## Configure and Start GUI Wallet
* If you want the GUI wallet, do as follows:
```
demouser@pi64 ~ $ su
pi64 ~ # ​chmod 777 ~/home/demouser/xsn-1.0.17/bin/xsn*
pi64 ~ # exit
```
* Download and unzip the bootstrap:
```
demouser@pi64 ~ $ wget https://github.com/X9Developers/XSN/releases/download/v1.0.13/bootstrap.dat.zip
demouser@pi64 ~ $ ​mkdir ~/.xsncore/
demouser@pi64 ~ $ unzip bootstrap.dat.zip -d ~/.xsncore
```
* Run your GUI wallet:
```
demouser@pi64 ~ $ ~/xsn-1.0.17/bin/xsn-qt
```
Let your wallet sync (it may take some time).

**Congratulations! Your Raspberry Pi 3 runs a GUI XSN wallet!**

## Configure and Start Headless Wallet

* If you want the Headless Wallet, do as follows:
```
demouser@pi64 ~ $ su
pi64 ~ # ​chmod 777 ~/home/demouser/xsn-1.0.17/bin/xsn*
pi64 ~ # exit
```
```
demouser@pi64 ~ $ ​mkdir ~/.xsncore/
demouser@pi64 ~ $ ​cp ~/xsn-1.0.17/bin/xsnd ~/.xsncore/
demouser@pi64 ~ $ ​cp ~/xsn-1.0.17/bin/xsn-cli ~/.xsncore/
demouser@pi64 ~ $ ​nano ~/.xsncore/xsn.conf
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
demouser@pi64 ~ $ ​wget https://github.com/X9Developers/XSN/releases/download/v1.0.13/bootstrap.dat.zip
demouser@pi64 ~ $ ​unzip bootstrap.dat.zip -d ~/.xsncore
```
* Run your wallet:
```
demouser@pi64 ~ $ ~/.xsncore/xsnd
```
Let your wallet sync (it may take some time).

* You can check if the wallet is synced:
```
demouser@pi64 ~ $ ​~/.xsncore/xsn-cli getblockchaininfo
```
Blocks should equal headers.

* You can check "AssetID":
```
demouser@pi64 ~ $ ​~/.xsncore/xsn-cli mnsync status
```
You should get "AssetID": 999.

**Congratulations! Your Raspberry Pi 3 runs a headless XSN wallet!**  
**You can now [set up your Raspberry Pi 3 to be your own TPoS merchant](https://github.com/hermesesus/XSN-pi/wiki/Be-your-own-TPoS-merchant-using-your-RPi)!** 