# Running XSN wallet on Raspberry Pi OS

## Prerequisites
* A Raspberry Pi 3 Model B or B+ (or more recent)
* An empty​ ​microSD card (≥ 16 GB strongly recommended)
* A regular computer to download the Raspberry Pi OS disk image and write it on your microSD card

## Downloading and Writing the Raspberry Pi OS disk image
**Raspberry Pi Imager** is a graphical SD card writing tool that works on Mac OS, Ubuntu and Windows, and is the easiest option for most users as it will download the image and install it automatically to the SD card.

* Go to https://www.raspberrypi.org/downloads/
* Download the latest version of Raspberry Pi Imager and install it.
* Connect an SD card reader with the SD card inside.
* Open Raspberry Pi Imager and choose Raspberry Pi OS from the list presented. According to your needs, download either the Desktop version or the Lite version (version without desktop environment).
* Choose the SD card you wish to write your image to.
* Review your selections and click 'WRITE' to begin writing data to the SD card.

### Enable Secure Shell (only if you want to login remotely using SSH)
After writing the image to the micro SD card, create an empty file called “ssh” (without extension) in the main directory of the card (BOOT partition). This causes the Secure Shell (ssh) to be enabled from the start and you will be able to login remotely.

### Pre-configure Wi-Fi

I would not recommend it, but you can run your Raspberry Pi with a wireless network connection. To avoid using a network cable for the initial setup, you can pre-configure the wireless settings:
* Create a file `wpa_supplicant.conf` on the microSD card (BOOT partition) with the following content. Note that the network name (ssid) and password need to be in double-quotes (like psk="password")
```
country=[COUNTRY_CODE]
ctrl_interface=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
    ssid="[WIFI_SSID]"
    psk="[WIFI_PASSWORD]"
}
```
* Replace `[COUNTRY_CODE]` with the ISO2 code of your country (e.g. US)
* Replace `[WIFI_SSID]` and `[WIFI_PASSWORD]` with the credentials for your own Wi-Fi.


## Booting
* Safely eject the microSD card from your computer.
* Begin with your Raspberry Pi powered off.
* Insert the Raspberry Pi OS microSD card into the Raspberry Pi.
* Apply power.

## Configuring Raspberry Pi OS
### Change password
* The default user is `pi`, and the password is `raspberry`.
* If you use the Desktop version, when you first start, Raspberry Pi OS will display a window asking you to change your password.
* If you use the Lite version, enter the following command:
```
sudo raspi-config
```
and select `Change User Password`.

### Set up the default pi account in such a way that it always requests password when using sudo
```
sudo nano /etc/sudoers.d/010_pi-nopasswd
```
* There's only one line:
```
pi ALL=(ALL) NOPASSWD: ALL
```
* Change it to:
```
pi ALL=(ALL) PASSWD: ALL
```
* To save your modifications, press ​`ctrl+x​`, followed by ​`y`​, then ​`Enter`​.

### Update Raspberry Pi OS
Open a Terminal Window and enter:
```
sudo apt update && sudo apt full-upgrade -y
```
### Install additional packages
Open a Terminal Window and enter:
```
sudo apt install ufw python virtualenv git unzip pv build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-all-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev htop curl bash-completion jq dphys-swapfile
```
### Change the Swap file size
If you have a Raspberry Pi with only 1GB RAM, you will not be able to build (compile) the wallet using the default swap file size. You need to increase the swap file size.
* Edit this file `/etc/dphys-swapfile`:
```
sudo nano /etc/dphys-swapfile
```
* Find this line:
```
CONF_SWAPSIZE=100
```
* Change it to:
```
CONF_SWAPSIZE=2048
```
* To save your modifications, press ​`ctrl+x​`, followed by ​`y`​, then ​`Enter`​.
* Then you will need to stop and start the service that manages the swapfile on Raspberry Pi OS:
```
sudo /etc/init.d/dphys-swapfile stop
sudo /etc/init.d/dphys-swapfile start
```
### Set up Uncomplicated Firewall (ufw)
Open a Terminal Window and enter:
```
sudo ufw allow OpenSSH     # Enter this line only if you connect remotely to your Raspberry Pi using SSH
sudo ufw allow 62583/tcp comment 'allow XSN mainnet'
sudo ufw enable
sudo systemctl enable ufw
sudo ufw status verbose
```
### Install fail2ban
Open a Terminal Window and enter:
```
sudo apt install fail2ban
```
### Build and install BerkeleyDB 4.8
* Open a Terminal Window and enter:
```
cd
wget 'http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz'
tar -xzvf db-4.8.30.NC.tar.gz
cd ~/db-4.8.30.NC/build_unix
../dist/configure --enable-cxx
make
sudo make install
```
* Check that there is a BerkeleyDB.4.8 folder in `/usr/local`
```
ls /usr/local
```
* Then create a symbolic link:
```
sudo ln -s /usr/local/BerkeleyDB.4.8 /usr/local/db4.8
sudo ln -s /usr/local/db4.8/include/* /usr/include/
sudo ln -s /usr/local/db4.8/lib/* /usr/lib/
```
## Build XSNCore
### Download XSN Source Code
```
cd
git clone https://github.com/X9Developers/XSN.git
```
### Build
```
cd ~/XSN/
./autogen.sh
./configure --disable-tests --disable-bench
```
Once done, enter:
```
make
```
Compiling may take a couple of hours. Once finished, do:
```
sudo make install
```
## GUI or CLI?
According to your needs, choose between using:
* [[Graphical User Interface (GUI)|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Raspberry-Pi-OS#configure-and-start-gui-wallet]]
* [[Command-Line Interface (CLI)|https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Raspberry-Pi-OS#configure-and-start-cli-wallet]]

**If you're going to use your Raspberry Pi to run a merchantnode (TPoS) or a masternode, choose CLI.**

### Configure and Start GUI Wallet
* Download and unzip the bootstrap:
```
cd
wget https://github.com/X9Developers/XSN/releases/download/v1.0.21/bootstrap.2.zip
mkdir ~/.xsncore/
unzip bootstrap.2.zip -d ~/.xsncore
```
* Run your GUI wallet:
```
xsn-qt
```
Let your wallet sync (it may take some time).

**Congratulations! Your Raspberry Pi runs a GUI XSN wallet!**

### Configure and Start CLI Wallet

* If you want the CLI Wallet, do as follows:
```
cd
mkdir ~/.xsncore/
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
maxconnections=256
shrinkdebugfile=1
logtimestamps=1
```
Replace the fields marked with ​XXXXXXX​ as follows:
  * **rpcuser**​: enter any string of numbers or letters, no special characters allowed (random values this will grant better security)
  * **rpcpassword​**: enter any string of numbers or letters, no special characters allowed (random values this will grant better security)

To save your modifications, press `ctrl+x`, followed by `y`, then `Enter`

* Download and unzip the bootstrap:
```
cd
wget https://github.com/X9Developers/XSN/releases/download/v1.0.21/bootstrap.2.zip
unzip bootstrap.2.zip -d ~/.xsncore
```
* Run your CLI wallet:
```
xsnd
```
Let your wallet sync (it may take some time).

* You can check if the wallet is synced:
```
xsn-cli getblockchaininfo
```
Blocks should equal headers.

* You can check "AssetID":
```
xsn-cli mnsync status
```
You should get "AssetID": 999.

**Congratulations! Your Raspberry Pi runs a CLI XSN wallet!**  

**You can now:**
* **[Set up your Raspberry Pi to be your own TPoS merchant](https://github.com/hermesesus/XSN-pi/wiki/Be-your-own-TPoS-merchant-using-your-RPi)**
* **[Run a Masternode on your Raspberry Pi](https://github.com/hermesesus/XSN-pi/wiki/XSN-Masternode-on-RPi)**