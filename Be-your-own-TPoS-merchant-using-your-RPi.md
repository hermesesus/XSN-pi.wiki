# Be your own TPoS merchant using your Raspberry Pi 3 B/B+

> **I am assuming that you have successfully set up the XSN HEADLESS wallet on your Raspberry Pi 3, following one of my guides (Follow the headless wallet chapter):**
> * [Running XSN wallet on 64-bit Gentoo for Raspberry Pi 3 B/B+](https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Gentoo-for-RPi)
> * [Running XSN wallet on 64-bit Xubuntu for Raspberry Pi 3 B/B+](https://github.com/hermesesus/XSN-pi/wiki/XSN-wallet-on-Xubuntu-for-RPi)

# Prerequisites
* Latest XSN wallet installed on your Raspberry Pi 3.
* Latest XSN wallet installed on your PC.
* A static external (public) IPv4 address.
* A well configured router with port 62583 forwarded to your Raspberry Pi local IP address (usually an address like this: 192.168.X.X).

# On your PC
## 1. Generate your “merchant address” (on your PC)

**The “merchant address” needs to be a legacy address (address starting with X).** 
 
* Open XSN wallet on your PC
* Open the debug console (Tools > Debug console)
* Execute this command to generate a legacy address (replace “alias” with the label you would like to give to your merchant address):
```
getnewaddress “alias” legacy
```
> e.g. `getnewaddress tpos legacy`

* The output will be called `“merchant address”`.
* Copy the `“merchant address”` you have just generated and paste it into a local document (such as Notepad).

## 2. Generate your “merchant address privkey” (on your PC)

In the debug console, execute `dumpprivkey` followed by the `“merchant address”` you have generated from step 1:
```
dumpprivkey “merchant address”
```
You will get a warning message along with an `“authorization code”`.
Enter this command:
```
dumpprivkey “merchant address” “authorization code”
```
* The output will be called `“merchant address privkey”`.
* Copy the `“merchant address privkey”` you have just generated and paste it into a local Notepad file.

## 3. Create the TPoS contract (on your PC)

* Open the TPoS tab.
* In the ​**Merchant Address​ box**, paste the `“merchant address”` you have generated from step 1.
* In the ​**Amount ​box**, enter the amount of XSN coins you would like to stake.  
Remember you need to have 1 extra XSN in your wallet. For instance, you hold 10,001 XSN, you input 10,000 XSN as the stake amount.
* In the **​Commission ​box**, input the lowest commission possible (1%) because you are your own merchant.
* Click on ​Stake​.  
You have just created your TPoS contract.

## 4. Obtain the Transaction ID “txid” (on your PC)

* Open the ​debug console ​and execute this command:
```
tposcontract list
```
* This will provide you with the Transaction ID (`“txid”`) of the contract you have just created.
* Copy the `“txid”` and paste it into a local Notepad file.

# On your Raspberry Pi 
## 5. Edit “merchantnode.conf” file (on your Raspberry Pi)

* Execute these commands:
```
~/.xsncore/xsn-cli stop
nano ~/.xsncore/merchantnode.conf
```
* Input the following line:
```
“alias” “merchantnode IP”:62583 “merchant address privkey” “txid”
```
> e.g. `tpos1 172.217.18.228:62583 XXXXXXXXXX XXXXXXXXXX`

  * `“alias”`​ is the name of your merchant node (it can be any name you want, e.g. `tpos1`).
  * `“merchantnode IP”`​ is the external (public) IP address of your Raspberry Pi.  
It must be a static IPv4 address.  
The IP is followed by the port number (:62583), e.g. `172.217.18.228:62583`
  * `“merchant address privkey”`​ was generated in step 2.
  * `“txid”`​ was obtained in step 4.

To save your modifications, press `​ctrl+x`​, followed by ​`y​`, then `​Enter`.

## 6. Edit “xsn.conf” file (on your Raspberry Pi)

* Execute this command:
```
nano ~/.xsncore/xsn.conf
```
* Add the following lines:
```
merchantnode=1
merchantnodeprivkey=“merchant address privkey”
externalip=XXX.XXX.XXX.XXX:62583
```
  * `“merchant address privkey”`​ was generated in step 2.
  * `“​externalip”​` is the same as ​`“merchantnode IP”` ​from step 5.

* The “xsn.conf” file should look like this now:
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
merchantnode=1
merchantnodeprivkey=“merchant address privkey”
externalip=XXX.XXX.XXX.XXX:62583
```
To save your modifications, press `​ctrl+x​`, followed by ​`y​`, then `​Enter`.

## 7. Restart your Raspberry Pi XSN wallet:
```
~/.xsncore/xsnd
```
* Let your wallet sync. 

* Check if the wallet is synced:
```
~/.xsncore/xsn-cli getblockchaininfo
```
`Blocks` have to equal `Headers`.

* Check “AssetID”:
```
~/.xsncore/xsn-cli mnsync status
```
You need to get `“AssetID”: 999`.

## 8. Start the merchantnode (on your Raspberry Pi)

* Once the wallet is synced, input the following command:
```
~/.xsncore/xsn-cli merchantnode start-alias “alias”
```
> e.g. `~/.xsncore/xsn-cli merchantnode start-alias​ ​tpos1`
* `“alias”` ​has been defined in step 5.
* The output should be: `​“result”: “successful”`

## 9. Show merchantnode status (on your Raspberry Pi)

* Execute the following command:
```
~/.xsncore/xsn-cli merchantnode list-conf
```
* The output should be: ​`“status”: “PRE_ENABLED”`
* You have to wait for your contract to get ​`“status”: “ENABLED”​`; it usually takes 15-30 minutes.

## 10. Start staking (on your Raspberry Pi)

* As soon as your contract gets `​“ENABLED”`​, input the following command:
```
~/.xsncore/xsn-cli setgenerate true 1 true “txid”
```
* `“txid”`​ was obtained in step 4.
* With this command, the merchantnode starts staking.

## 11. Get staking status (on your Raspberry Pi)

* Execute the following command:
```
~/.xsncore/xsn-cli getstakingstatus
```
* You should get the following output:
```
“validtime”: true,
“haveconnections”: true,
“walletunlocked”: true,
“mintablecoins”: true,
“enoughcoins”: false,
“mnsync”: true,
“merchantsync”: true,
“staking status”: true,
“staking tpos txid”: “txid”
```

**Congratulations! Your Raspberry Pi is now staking XSN!**