# Introduction

Communication between Souliss nodes is based on vNet a transport protocol that allow the handling of multiple communication interface and the routing and bridging between them, so each node has one or more addresses according to the below table

| Media | Range Start |  Range End |
|---|---|---|
| M1 – UDP/IP  |  0x0000 | 0x00FF |
| M1 – UDP/IP in User Mode | 0x0100 | 0x64FF |
| M2 - 2.4 GHz IEEE 802.15.4 | 0x6500 | 0xAAFF |
| M3 – UDP/IP Broadcast | 0xAB00 | 0xBBFF |
| M4 – Not Used | 0xBC00 | 0xCCFF |
| M5 – USART | 0xCE00 | 0xDFFF |

| Address | Description |
| --- | --- |
| 0xFF01 - 0xFCFF | Multicast address |
| 0xFDFF | Broadcast (that cannot be re-broadcasted) |
| 0xFEFF | Broadcast (that has been re-broadcasted) |
| 0xFFFF | Broadcast (that can be re-broadcasted) |

The vNet frames itself can be included in other transport protocol used for the communication, this happen when IP is used, and in that case a match between the vNet and relevant IP address is required.

Assign an address require the use of
```C SetAddress(address,subnet, supernode); ``` more details [here.](Supported Network Architecture)

## Use of Ethernet / IP nodes

Nodes that communicate over Ethernet needs an address on Media 1, that shall match the assigned IP address in the last byte. An example to assign both IP address and vNet one for Media 1 follows

```C 
// Define the network configuration according to your router settings
uint8_t ip_address[4]  = {192, 168, 1, 77};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
#define Gateway_address 77
#define myvNet_address  ip_address[3]       // The last byte of the IP address (77) is also the vNet address
#define myvNet_subnet   0xFF00
#define myvNet_supern   Gateway_address

void setup()
{   
    ...

     // Set network parameters
    Souliss_SetIPAddress(ip_address, subnet_mask, ip_gateway);
    SetAsGateway(myvNet_address);   
}
```

The *myvNet_address* match the last (is the third, because array start from zero) byte of the IP address, this gives to every node a simple way to get an IP address starting from the vNet one. For this reason the first three bytes are called *BASE_IP_ADDRESS* and the last byte is the vNet address.

### Remove dependency between vNet and IP address

In your network at least the [Gateway](Gateway) node shall use an address on Media 1, this because the [user interfaces](User Interfaces) communicate through that communication media on vNet. If there are more Ethernet / IP nodes they can either use a Media 1 or Media 3 address, where the difference is that Media 3 doesn't need a bind between the vNet and IP address.

Communication on Media 3 is through IP broadcast, nodes identify packets relevant for them using the vNet address included in the frame. This is generally useful if your nodes get an address through DHCP and so you cannot predict it while assign the vNet one.

## Arduino Ethernet Library compatibility mode

Souliss doesn't use the standard Arduino Ethernet Library for several reasons, but for compatibility is offered the opportunity to run the methods from the Arduino Ethernet Library also in the Souliss based sketchs.

This works only for the Ethernet controller Wiznet W5100/W5200/W5500, but isn't supported for Ethernet controller based on uIP (Microchip ENC28J60 and MRF24WB0MA) and other IP devices that doesn't use Wiznet transceiver.

Start the compatibility mode require to include ```#include "conf/Webhook.h"``` as [configuration](Framework Configuration) parameter, once done is expected that all library based on Arduino Ethernet Library can work directly without or with minor modification. The Ethernet.begin methods doesn't require the MAC address, as is set into the *conf/eth/ethUsrCfg.h* configuration file.

### Static IP Address

Insert after the #includes
```C
IPAddress ip(192, 168, 1, 77);
IPAddress gateway(192, 168, 1, 1);
IPAddress subnet(255, 255, 0, 0);
```

Insert in the setup()
```C
Ethernet.begin(ip, gateway, subnet);
SetAsGateway(ip[3]);
```

### Use a Dynamic IP address using DHCP

Insert after the #includes
```C
IPAddress ip(192, 168, 1, 77);
IPAddress gateway(192, 168, 1, 1);
IPAddress subnet(255, 255, 0, 0);
```

Insert in the setup()
```C
// Try to reach a DHCP server for an IP address
if(Ethernet.begin()##0)
	Ethernet.begin(ip, gateway, subnet);		
else
	ip # Ethernet.localIP();					
	
	SetAsGateway(ip[3]);						
												
```

Have care, the use of DHCP and DNS require large amount of RAM and FLASH. 

## Dynamic Addressing

As feature the automatic addressing is available, in this case the [Gateway](Gateway) node acts as addressing server, providing a subnet and an address to nodes. Values are then stored in the EEPROM and reused each time.
This features works for all media and can be mixed in network that has also nodes with static vNet address assigned.

To enable the dynamic addressing use ```#include "conf/DynamicAddressing.h"``` configuration option, then

On the [Gateway](Gateway) node use ```SetAddressingServer();``` and assign an IP address if required, on the peer node that need to get an address

```C
SetDynamicAddressing();
GetAddress();
```

For some devices the Dynamic Addressing option maybe not available or can be the only usable option, refer to the detail page of the transceiver for further information.