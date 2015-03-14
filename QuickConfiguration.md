# Quick Configuration Mechanism #

The Quick Configuration is a simplified way for the configuration of the framework, that basically allow to specify the hardware configuration and then load the proper drivers and code. 

As first option you can configure your setup directly into the conf/QuickCfg.h file before compile and load your code in the board. But is more comfortable to define those parameters directly [into the setch](inSketch), so that you haven't to modify the QuickCfg.h file every time that you compile a node.

## Enable Quick Configuration ##

```C
/**************************************************************************/
/*!
Enable quick configuration, if enabled discard configuration parameters
from other files and build the configuration only accordingly to details
inserted in this file.
	
If disabled, the configuration goes in Detailed Configuration mode
	        
Value       Media
0x00        Disabled (Default)
0x01	    Enabled	
*/
/**************************************************************************/
#define	QC_ENABLE			0x01
```

The quick configuration is enabled by default, but is not the only way to configure Souliss. We will not give details here about advanced configuration modes, but Quick Configuration will cover almost all the cases.

The next step is the selection of the hardware platform, in the file are listed the supported configuration and is just required to insert the relevant value into the QC_BOARDTYPE define.

## Select the Board Type ##

```C
/**************************************************************************/
/*!
Select the used board type and the associated media interface (wireless,
ethernet or WiFi), using this option no other configuration is required
for standard nodes.
	
Standard configuration is always possible
	        
Value      
0x00    No selection (Default)
0x01	Freaklabs Chibiduino (2.4 GHz Wireless)
0x02	Freaklabs Chibiduino with Ethernet Shield (W5100)
0x03    Arduino Ethernet (W5100) 
0x04	Arduino with Ethernet Shield (W5100)
0x05	Arduino with ENC28J60 Ethernet Shield
0x06	KMTronic DINo v1	
0x07	Olimex AVR-T32U4 with MOD-ENC28J60 (UEXT)
0x08	Olimex OLIMEXINO-32U4 with MOD-ENC28J60 (UEXT)
0x09	Olimex OLIMEXINO-328 with MOD-ENC28J60 (UEXT)
0x0A	Olimex AVR-T32U4 with MOD-WIFI (UEXT)	
0x0B	Olimex OLIMEXINO-32U4 with MOD-WIFI (UEXT)
0x0C	Olimex OLIMEXINO-328 with MOD-WIFI (UEXT)
0x0D	Olimex AVR-T32U4 with MOD-ENC28J60 and MOD-IO (UEXT)
0x0E	Olimex OLIMEXINO-32U4 with MOD-ENC28J60 and MOD-IO (UEXT)
0x0F	Olimex OLIMEXINO-328 with MOD-ENC28J60 and MOD-IO (UEXT)
0x10	Olimex AVR-T32U4 with MOD-WIFI and MOD-IO (UEXT)
0x11	Olimex OLIMEXINO-32U4 with MOD-WIFI and MOD-IO (UEXT)
0x12	Olimex OLIMEXINO-328 with MOD-WIFI and MOD-IO (UEXT)		
0x13	Olimex AVR-T32U4 with MOD-ENC28J60 and MOD-IO 2(UEXT)
0x14	Olimex OLIMEXINO-32U4 with MOD-ENC28J60 and MOD-IO 2(UEXT)
0x15	Olimex OLIMEXINO-328 with MOD-ENC28J60 and MOD-IO 2(UEXT)
0x16	Olimex AVR-T32U4 with MOD-WIFI and MOD-IO 2(UEXT)
0x17	Olimex OLIMEXINO-32U4 with MOD-WIFI and MOD-IO 2(UEXT)
0x18	Olimex OLIMEXINO-328 with MOD-WIFI and MOD-IO2(UEXT)
0x19	Olimex AVR-T32U4 with MOD-ENC28J60 and MOD-RGB(UEXT)
0x1A	Olimex OLIMEXINO-32U4 with MOD-ENC28J60 and MOD-RGB(UEXT)
0x1B	Olimex OLIMEXINO-328 with MOD-ENC28J60 and MOD-RGB(UEXT)
0x1C	Olimex AVR-T32U4 with MOD-WIFI and MOD-RGB(UEXT)
0x1D	Olimex OLIMEXINO-32U4 with MOD-WIFI and MOD-RGB(UEXT)
0x1E	Olimex OLIMEXINO-328 with MOD-WIFI and MOD-RGB(UEXT)	
0x20	KMP Electronics DINo v2
0x30	DFRobots XBoard Relay
0x31	DFRobots XBoard
0x40	Freaklabs Chibiduino with ENC28J60 Ethernet Shield
0x41	Arduino Ethernet (or Ethernet Shield) with USART 
0x42	Arduino with ENC28J60 Ethernet Shield and USART
0x43	Arduino with USART
0x44	Arduino Ethernet (or Ethernet Shield) with Nordic nRF24L01 or nRF24L01+
0x45	Arduino with ENC28J60 Ethernet Shield and  Nordic nRF24L01 or nRF24L01+
0x46	Arduino with Nordic nRF24L01 or nRF24L01+	
0x47	Arduino with W5200 Ethernet Shield
0x48	Arduino with W5500 Ethernet Shield
*/
/**************************************************************************/
#if(QC_ENABLE)
#	define	QC_BOARDTYPE			0x00
#endif
```

As example, if you are planning to use an Arduino with Ethernet Shield (W5100) you will edit the file including *0x04*

```C
#if(QC_ENABLE)
#	define	QC_BOARDTYPE			 0x04
#endif
```

From this step the framework knows which are the requested drivers to use, then we need to specify if your node shall be a gateway. 

## Enable a Gateway, if needed ##

```C
/**************************************************************************/
/*!
Select the requested gateway type (if needed), a gateway node collects
data from all the other in the network and make the same available to
external interfaces.
	        
Value       
0x00    No selection (Default)
0x01    Gateway
0x02	Gateway and Data Persistance
0x03	Gateway with Arduino Ethernet Library Compatibility
0x04	Gateway with Arduino Ethernet Library Comp. and Data Persistance
0x05	Gateway with LASTIN Mode
0x06 	Gateway with Arduino Ethernet Library Comp. and LASTIN Mode
*/
/**************************************************************************/
#if(QC_ENABLE)
#	define	QC_GATEWAYTYPE			0x00
#endif
```

A gateway node can collect data from all other in the network and makes them available to all supported user interfaces, by default selecting !Gateway the data will be provided only via MaCaco.

If you want to transfer data using an external library based on Arduino Ethernet Library the proper gateway option need to be selected.

More the [Persistance Mode](Interfaces) can be activated, this allow a single node to retrieve data from all others in the network. Refer to [this link](Interfaces) for limits.

## Enable an Interface, if needed ##

```C
/**************************************************************************/
/*!
Select the interfaces for data retrieving, those can be used either on
gateway or peer nodes.
	
Value
0x00    No selection (Default)
0x01	HTTP Command Parser
0x02	openHAB HTTP XML Interface
0x03	openHAB UDP XML Interface
		
/**************************************************************************/
#if(QC_ENABLE && !defined(INTERFACE_INSKETCH))
#	define	QC_INTERFACE		0x00
#endif
```

Interfaces are piece of code that makes data available over different type of protocol, this make easy to integrate Souliss with external user interface.

## Nodes with Ethernet, IP Configuration ##

```C
/**************************************************************************/
/*!
IP Base Configuration 

The IP address of Ethernet boards is defined as merge of a IP Base Address and the vNet address, to get this the DEFAULT_BASEIPADDRESS[] shall not contain the bits that are zero on the subnet mask, the last bits are set with the vNet address.
	
Below are listed some example of valid and not valid configurations, the default configuration match the one used for most of home networks routers.
	
Example of valid configuration are:
- IP 192.168. 0.0  / SUBNETMASK 255.255.255.0
- IP 192.168. 1.0  / SUBNETMASK 255.255.255.0
- IP 192.168.10.0  / SUBNETMASK 255.255.255.0
- IP 192.168. 0.0  / SUBNETMASK 255.255.  0.0
Example of wrong configuration are:	
- IP 192.168. 0.12  / SUBNETMASK 255.255.255.0	(WRONG)
- IP 192.168. 10.0  / SUBNETMASK 255.255. 0.0	(WRONG)

*/
/**************************************************************************/
#if(QC_ENABLE)
const uint8_t DEFAULT_BASEIPADDRESS[] = {192, 168, 1, 0};
const uint8_t DEFAULT_SUBMASK[] = {255, 255, 255, 0};
const uint8_t DEFAULT_GATEWAY[] = {192, 168, 1, 1};
#endif
```

All nodes into the Souliss networks has a vNet address, this address is a two bytes where the first byte define the media and the other the node number. This vNet address needs to be translated into an IP one if you will to move you vNet data over an Ethernet/IP network.

You need to move vNet over IP if you would like to communicate with the Android application and/or with a Modbus TCP master, could be that you will to get or send data to other nodes via IP (you could also without). Basically all Souliss installation needs an IP configuration.

The use of vNet over IP is designed to be into a LAN (or over a VPN) so the data that you specify are valid for all nodes. To understand how to perform this configuration, you need to know that the IP address of an Ethernet/IP Souliss node is related to the vNet address of the node itself. So, you need to specify only partially the IP address.

Let's do an example, you have a node where the vNet address is 0x0011 (that decimal is 17) and you have your router address as 192.168.1.1 with subnet mask 255.255.255.0

```C
#define network_address_1	0x0011 			// 0x0011 is equal to 17 in decimal
```

You need to specify only the network of your router as DEFAULT_BASEIPADDRESS[] for Souliss, so 192.168.1.0, that is the router IP address filtered by the subnetmask, so

```C
#if(QC_ENABLE)
const uint8_t DEFAULT_BASEIPADDRESS[] = {192, 168, 1, 0};
const uint8_t DEFAULT_SUBMASK[] = {255, 255, 255, 0};
const uint8_t DEFAULT_GATEWAY[] = {192, 168, 1, 1};
#endif
```

The IP address of your Souliss device will be the sum of the BAEIPADDRESS and the sum of it's vNet address on the last byte, so 192.168.1.17. You should be able to ping it, that means that your configuration is working properly.

The MAC address is set automatically to a Locally Administered one, you need to move into a detailed configuration if you would set it to different one.

### Use a direct IP configuration or DHCP ###

The IP configuration as described before gives to the user a full control of the vNet setup, but for an easy approach you can even configure an IP address directly into your sketch.

Before the _setup()_ include the following to define your IP configuration parameters
```C
// Define the network configuration
uint8_t ip_address[4]  = {192, 168, 1, 17};
uint8_t subnet_mask[4] = {255, 255, 255, 0};
uint8_t ip_gateway[4]  = {192, 168, 1, 1};
```

Into the _setup()_ use that parameters
```C
Souliss_SetIPAddress(ip_address, subnet_mask, ip_gateway);
SetAsGateway((U16)ip_address[3]); // Use 17 as vNet Address	
```

Alternatively you can use the standard Arduino Ethernet Library to define an IP address or to use DHCP and DNS, follow [Arduino Ethernet Library guide](Arduino Ethernet Library) as reference.