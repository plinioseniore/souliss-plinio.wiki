# Introduction #

If you are not used with Arduino and its enviroments, here there is a step by step guide with relevant screenshots. Is based on Windows, but is similar for people that use Arduino IDE under Linux.

## Prerequisites ##

You should be able at least to compile and have the [Blink](http://www.arduino.cc/en/Tutorial/Blink) example running on your board, if not start from the [Getting started guide](http://www.arduino.cc/en/Guide/HomePage) from Arduino.

## Lets start ##

At time of this guide the Arduino IDE supported in Souliss is the 1.6.3, the latest Souliss release is the v7.0.3 and latest SoulissApp is the 1.5.1, use the latest [available](Download) at your time.

In this guide it will be shown how to load the [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino) sketch on an Arduino Ethernet or any other compatible board/shield based on Wiznet W5100, if you have an Ethernet Shield based on Microchip ENC28J60 the reference example is [e01_HelloWorld_uIP](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld_uIP/e01_HelloWorld_uIP.ino)

### Get the latest Souliss framework code ###

From your IDE, using the [Library Manager](http://www.arduino.cc/en/guide/libraries) you can download the latest public available release

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/01_LibraryManager.png?raw=true)

Type *souliss* in the search bar, and click on Install

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/02_DownloadSouliss.png?raw=true)

You can also install manually the library, from the [download](https://github.com/plinioseniore/souliss-plinio/wiki/Download) page use the zip file and import into the Arduino IDE.

### For Arduino Ethernet or Shield based on Wiznet W5100 (official Arduino Ethernet Shield)

Now you should see the *souliss* library into the Example menu, select the first example in the *ethernet* submenu

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/03_Example01.png?raw=true)

In the description of the example are listed the hardware devices for which that example is configured

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/04_Runthiscodeon.png?raw=true)

The example [e01_HelloWorld](https://github.com/souliss/souliss/blob/friariello/examples/ethernet/e01_HelloWorld/e01_HelloWorld.ino) get the IP address in DHCP from your router, so you don't need to setup any network configuration in your sketch. This isn't always true, but is the easiest way to start.

### For Arduino Ethernet or Shield based on Microchip ENC28J60

The Microchip ENC28J60 Ethernet controller doesn't offer an embed IP stack, so you should use the uIP stack included in vNet. Due to RAM size constrain, in this case the IP address is static and assigned in the sketch and no DHCP support is offered.

So just change the below lines in your sketch to match a valid IP address in your network
<code>
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
#define Gateway_address 77
#define myvNet_address  ip_address[3]       // The last byte of the IP address (77) is also the vNet address
#define myvNet_subnet   0xFF00
#define myvNet_supern   Gateway_address
</code>

Ensure that the last byte in *ip_address* match the *Gateway_address* and then compile and load the sketch.

### Open SoulissApp and connect to your device

Connecting you smartphone on the same LAN/WLAN network where your Arduino Ethernet is connected, it will be enough to open SoulissApp to see the IP address of your nodes displayed.  

![](https://github.com/souliss/wiki-images/blob/master/yourfirstupload/05_SoulissApp.png?raw=true)

Now SoulissApp will guide you through the first setup process, it will collect from the [Gateway](Gateway) the list of [Typicals](Typicals) (Typicals are the functionality available with the node) and so without any further configuration [SoulissApp](SoulissApp) can control your node.

## What's Next

If what you got looks promising, consider that this is just a few of the potential of Souliss. There are several steps that you can move forward:

* Build a network with multiple nodes
* Include in your network nodes connected in wireless (point-to-point) and wired (RS485)
* Create logic that runs on nodes in a distributed fashion, without be based on a central node
* Use openHAB as automation server to connect your nodes to Internet