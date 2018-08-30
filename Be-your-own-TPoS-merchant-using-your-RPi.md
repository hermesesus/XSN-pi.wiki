# Be your own TPoS merchant using your Raspberry Pi 3 B/B+

> **I am assuming that you have followed my guide and successfully set up the XSN headless wallet on your Raspberry Pi 3.**  
> If not, before you go further, choose and follow the guide that suits you:
> * [Running XSN headless wallet on 64-bit Gentoo for Raspberry Pi 3 B/B+](https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Gentoo-for-RPi)
> * [Running XSN wallet on 64-bit Xubuntu for Raspberry Pi 3 B/B+](https://github.com/hermesesus/XSN/wiki/XSN-wallet-on-Xubuntu-for-RPi) (Follow the headless wallet chapter)

# Prerequisites
* Latest XSN wallet installed on your Raspberry Pi 3.
* Latest XSN wallet installed on your PC.
* A static external (public) IPv4 address.
* A well configured router with port 62583 forwarded to your Raspberry Pi local IP address (usually an address like this: 192.168.X.X).

# On your PC
## Generate your “merchant address” (on your PC)

**The “merchant address” needs to be a legacy address (address starting with X).** 
 
* Open XSN wallet on your PC
* Open the debug console (Tools > Debug console)
* Execute this command to generate a legacy address (replace “alias” with the label you would like to give to your merchant address):
```
getnewaddress “alias” legacy
```
> e.g., `getnewaddress tpos legacy`

* The output will be called `“merchant address”`.
* Copy the `“merchant address”` you have just generated and paste it into a local document (such as Notepad).

## Generate your “merchant address privkey” (on your PC)

In the debug console, execute `dumpprivkey` followed by the `“merchant address”` you have generated from step 1:
```
dumpprivkey “merchant address”
```
* The output will be called `“merchant address privkey”`.
* Copy the `“merchant address privkey”` you have just generated and paste it into a local Notepad file.

## Create the TPoS contract (on your PC)

* Open the TPoS tab.
* In the ​**Merchant Address​ box**, paste the `“merchant address”` you have generated from step 1.
* In the ​**Amount ​box**, enter the amount of XSN coins you would like to stake.  
Remember you need to have 1 extra XSN in your wallet. For instance, you hold 10,001 XSN, you input 10,000 XSN as the stake amount.
* In the **​Commission ​box**, input the lowest commission possible (1%) because you are your own merchant.
* Click on ​Stake​.  
You have just created your TPoS contract.

## Obtain the Transaction ID “txid” (on your PC)

* Open the ​debug console ​and execute this command:
```
tposcontract list
```
* This will provide you with the Transaction ID (`“txid”`) of the contract you have just created.
* Copy the `"txid"` and paste it into a local Notepad file.

# On your Raspberry Pi 
## Edit “merchantnode.conf” file (on your Raspberry Pi)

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
It must be a static IP address.  
The IP is followed by the port number (:62583), e.g. `172.217.18.228:62583`
  * `“merchant address privkey”`​ was generated in step 2.
  * `“txid”`​ was obtained in step 4.

To save your modifications, press `​ctrl+x`​, followed by ​`y​`, then `​Enter`.
