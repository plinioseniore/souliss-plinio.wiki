# vNet drivers for the WiFi ESP8266 Module (Preliminary)

The ESP8266 module is a SOC (System On Chip) sold by Espressif that has been used by several manufacturer to produce small USART to WiFi transceiver as breakout board. The picture below shows one of the most common module produced by AI-Thinkers.

![](https://github.com/souliss/wiki-images/blob/master/vNet/ESP8266/ESP8266.png?raw=true)

There are several people working on the open-source firmware of this module, and most of them share the same set of AT commands and behavior, but in any case the high number of different manufacturer and the continue work on the firmware of this module may create compatibility issues, at the end of this page you can find the set of AT command used in Souliss, this will let you evaluate the compatibility of your module.

## Support Details

The ESP8266 WiFi module is a cheap and low performance alternative to Wiznet W5100/W5200/W5500 Ethernet transceiver, even if can be used for either nodes running as [Gateway](Gateway) and Peer, the use on Gateway is not recommended.

### Hardware Configuration

The connection is through the microcontroller USART, so you should cross connect the TX and RX pin of you microcontroller with RX and TX of your ESP8266 module. Take in consideration that ESP8266 runs at 3.3V and connection with boards running at 5V may require level translation (the ESP8266 breakout module may have level translator onboard).

### Configure your Souliss node to communicate over an ESP8266

This module runs using the M1 (UDP/IP Unicast) and M3 (UDP/IP Broadcast) of vNet communication layer, where M1 is used only for communication with the [User Interfaces](User Interfaces) and M3 for communication between nodes.

*  Node set as [Gateway](Gateway) use M1 + M3
*  Node set as Peer use M3 only 

Add the following configuration files in order to setup your ESP8266

```C
#include "conf/wifiESP8266.h"
```

If the node is used as gateway, the *Gateway.h* configuration file shall be included before the two above listed files.

### Address Configuration

The driver use by default the [Dynamic Addressing](Dynamic Addressing) mode because the IP address cannot be set manually, so you could only specify addresses for M3 or let the module get an M3 address automatically.

In case of a gateway node, with statically assigned addresses
```C
...

#include "conf/Gateway.h"
#include "conf/wifiESP8266.h"

...

#define	Gateway_address	0xAB01
#define	Peer_address	0xAB02

...

setup()
{
  GetDHCPAddress();
  SetAddress(Gateway_address, myvNet_subnet, myvNet_supern);
  SetAsPeer(Peer_address, 1);
}
```

In case of a peer node, with statically assigned addresses
```C
...

#include "conf/wifiESP8266.h"

...

#define	Gateway_address	0xAB01
#define	Peer_address	0xAB02

...

setup()
{
  SetAddress(Peer_address, myvNet_subnet, myvNet_supern);
}
```

## Advanced Details

### Communication Details

The ESP8266 is an USART to WiFi transceiver oriented to client-server use where the ESP8266 module is the client, this approach doesn't fit for Souliss and its vNet communication layer, that follows a peer-to-peer approach. The ESP8266 by default doesn't provide any information on the IP header, forcing to use AT commands at any time and slowing down the communication.

To avoid this, the following approach has been used:

* The communication as peer-to-peer  is UDP/IP Broadcast using a known destination port (port 230)
* The communication as client-server is UDP/IP Unicast   using the source (client) port

The peer-to-peer communication is used between nodes, that are supposed to be located on the same broadcas domain (connected to the same switch) and the use of a known destination port doesn't have any downside.
The client-server communication is used with the user interface [SoulissApp](SoulissApp) or [openHAB](openHAB Binding).

The module used in test was able to handle up to three sockets:

* Socket 0 to listen UDP/IP port 230
* Socket 1 to send UDP/IP Broadcast on port 230
* Socket 2 to send UDP/IP Unicast   on port 23000

The Socket 2 will be dynamically bind the IP address of the first user interface that connects, so support for multiple user interface isn't available.

### Used Set of AT Commands

The following list the used AT commands and the expected behavior

| AT Command | Description | ESP8266 Expected Response  |
| ------------- |:-------------:| -----:|
| AT+RST | Software reset of the ESP8266 module | - |
| AT+CWJAP="<ssid>","<password>"| Connect to a WiFi network | OK |
| AT+CIFSR | Module IP address | 192.168.1.77 (example IP address) |
| AT+CIPMUX=1 | Set multiple connection mode | OK |
| AT+CIPSERVER=0,230 | Start listening on port 230 for UDP and TCP | OK | 
| AT+CIPSTART=1,"UDP","192.168.1.255",230 | Open the socket to send broadcast data | OK |
| AT+CIPSEND=1,5 > 12345 | Send broadcast data | SEND OK |
| AT+CIPSTATUS | Returns the IP address and port of the last incoming frame | +CIPSTATUS:0,"UDP","192.168.1.50",23000,1 |

Received data as UDP/IP 230 for either broadcast and unicast
```
+IPD,1,10:1234567890
OK
```
