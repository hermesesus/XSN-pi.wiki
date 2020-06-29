# Run a Masternode on your Raspberry Pi

> **I am assuming that you have successfully set up the XSN CLI wallet on your Raspberry Pi, following my guide (Follow the CLI wallet chapter):**
> * [Running XSN wallet on Raspberry Pi OS](https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Raspberry-Pi-OS#configure-and-start-cli-wallet)


# Prerequisites
* Latest XSN Core wallet installed on your Raspberry Pi (Raspberry Pi 3 B/B+ or more recent).
* Latest XSN Core wallet installed on your PC.
* A static external (public) IPv4 address.
* A well configured router with port 62583 forwarded to your Raspberry Pi local IP address (usually an address like this: 192.168.X.X).

# On your PC
## 0. Enable Masternode Tab (on your PC)
* Open the XSN Core wallet on your PC
* Go to **Settings** -> **Options** -> **Wallet**
* Tick the box for the option 'Show Masternode Tab'
* Close the XSN Core wallet on your PC then restart it (in order to activate the changes).

## 1. Generate your "masternode address" (on your PC)

**The "masternode address" needs to be a legacy address (address starting with uppercase X).** 
 
* Open the debug console in the XSN Core wallet on your PC (Tools > Debug console)
* Execute this command to generate a legacy address (replace [alias] with the label you would like to give to your "masternode address"):
```
getnewaddress [alias] legacy
```
> e.g. `getnewaddress mn01 legacy`

* The output will be called `[masternode address]`.
* Copy the `[masternode address]` you have just generated and paste it into a local document (such as Notepad).

## 2. Send exactly 15 000 XSN to your newly generated masternode address (on your PC)

## 3. Generate your Masternode Private Key (on your PC)

In the debug console, execute:
```
masternode genkey
```
* The output will be called `[masternode privkey]`.
* Copy the `[masternode privkey]` you have just generated and paste it into a local Notepad file.

## 4. Get the Collateral Output (on your PC)

In the debug console, execute:
```
masternode outputs
```
* You will get a hash = `[collateral output]`, followed by a number (index) = `[collateral output index]`.
* Copy both of them (paste them into a local Notepad file).

## 5. Create/Edit 'masternode.conf' file (on your PC)

* Close the XSN Core Wallet on your PC.
* Go to your 'XSNCore' folder on your PC.
> **Note**: The path of the XSNCore data directory depends on the OS you're using:
>  * Windows: `%APPDATA%\XSNCore\`
>  * Mac OS: `~/Library/Application Support/XSNCore/`
>  * Linux: `~/.xsncore`
* Create/Edit the 'masternode.conf' file in the 'XSNCore' folder.
* Input the following:
```
[alias] [masternode IP]:62583 [masternode privkey] [collateral output] [collateral output index]
```
> e.g. `mn01 172.217.18.228:62583 XXXXXXXXXXXXXXXXXXXX XXXXXXXXXXXXXXXXXXXX 0`

  * `[alias]`​ is the name of your masternode (it can be any name you want, e.g. `mn01`).
  * `[masternode IP]`​ is the external (public) IP address of your Raspberry Pi.  
It must be a static IPv4 address.  
The IP is followed by the port number (:62583), e.g. `172.217.18.228:62583`
  * `[masternode privkey]`​ was generated in step 3.
  * `[collateral output]` & `[collateral output index]`​ were obtained in step 4.

Save your modifications.
> **Note**: The masternode private key is not the same as a wallet private key. Never put your wallet private key in the masternode.conf file.

## 6. Open your XSN Core Wallet and let it sync (on your PC)

# On your Raspberry Pi 
## 7. Edit 'xsn.conf' file (on your Raspberry Pi)

* Execute this command:
```
xsn-cli stop
nano ~/.xsncore/xsn.conf
```
* Add the following lines:
```
masternode=1
masternodeprivkey=[masternode privkey]
externalip=[masternode IP]:62583
```
  * `[masternode privkey]`​ was generated in step 3.
  * `[masternode IP]`​ is the external (public) IP address of your Raspberry Pi (the same as in step 5).

* The 'xsn.conf' file should look like this now:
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
masternode=1
masternodeprivkey=[masternode privkey]
externalip=XXX.XXX.XXX.XXX:62583
```
To save your modifications, press `​ctrl+x​`, followed by ​`y​`, then `​Enter`.

## 8. Restart your Raspberry Pi XSN wallet:
```
xsnd
```
* Let your wallet sync. 

* Check if the wallet is synced:
```
xsn-cli getblockchaininfo
```
`Blocks` have to equal `Headers`.

* Check “AssetID”:
```
xsn-cli mnsync status
```
You need to get `“AssetID”: 999`.

# On your PC
## 9. Start the masternode (on your PC)

> **Note**: Make sure that both XSN Core wallets on your Raspberry Pi **and** your PC are fully synchronized before proceeding with the following.

On your PC, go to “My Masternodes” tab, click on the Masternode you want to start, then press “Start alias”.

# On your Raspberry Pi
## 10. Verify that the Masternode has actually started (on your Raspberry Pi)

Input the following command:
```
xsn-cli masternode status
```
* The output should be `"status": "Masternode successfully started"`.
* If it says "not capable" instead, you should check your configuration again, and make sure your 15 000 XSN are on a legacy address and not a segwit address.

**Congratulations! You have set up your XSN Masternode on your Raspberry Pi!**