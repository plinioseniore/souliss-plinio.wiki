# Introduction #

Into a distributed network as the Souliss one it can be useful to collect data into a single point, this is in contrast with the distributed architecture but gives freedom for some application.

Generally the Gateway is used only for the user interfaces that in this way get all data without a prior knowledge of the network itself, the result is a network that is distributed for the execution of logics and data collection rather is centralized into the data presentation to an user interface.

## Configure a Gateway ##

The Gateway functionality can be selected into the QuickConfiguration file using one of the following options

```C
/**************************************************************************/
/*!
Select the requested gateway type (if needed), a gateway node collects
data from all the other in the network and make the same available to
external interfaces.
	        
	Value       
        0x00    No selection (Default)
	0x01	Gateway
	0x02	Gateway and Data PERSISTANCE Mode
	0x03	Gateway with Arduino Ethernet Library Compatibility
	0x04	Gateway with Arduino Ethernet Lib Comp and Data PERSISTANCE Mode
	0x05	Gateway with LASTIN Mode
	0x06 	Gateway with Arduino Ethernet Lib Comp and LASTIN Mode
*/
/**************************************************************************/
#if(QC_ENABLE && defined(GATEWAYTYPE_INSKETCH))	
  #	define	QC_GATEWAYTYPE			0x00
#endif
```

A Gateway selected node (0x01) is able to collect data from other nodes via MaCaco on an event basis, data aren't store and just goes though the Gateway to the MaCaco user interfaces (like [SoulissApp](SoulissApp)) that have subscribed it.
To store locally data from other nodes and serve them through the interfaces use Persistence and !LastIn mode, otherwise only data owned by the node are available.

Additionally compatibility with standard [Arduino Ethernet Library](Arduino Ethernet Library).

# Persistence Mode #

The Persistance Mode is a functionality available for Gateway nodes that makes them able to store data coming from all the network, those data can later be served using polling protocol as per active Interfaces.

If the Persistence Mode is active, the static use of RAM will increase drastically according to the number of NODES and SLOT configured in your network. 

As rule the increase of RAM can be calculated as
```C
_increasedRAM_ # 2 * MaCaco_SLOT * MaCaco_NODES
```

(Nodes, Slot) | Increase in RAM
--- | ---
30, 35 | 1500 bytes
45, 24 | 2160 bytes
70, 4 | 560 bytes
8, 10 | 160 bytes

As default, the number of nodes and slot is set as (45, 24) and the increase of RAM is of 2160 bytes. In order to run the Persistance mode with this number of nodes and slot is required a microcontroller with more than 4 Kbytes of RAM.

If you are using a microcontroller with less RAM, you can either reduce the number of nodes and slot to fit the needed RAM into the limits. 

## Retrieve data in Persistence Mode ##

Once data are collected in the gateway those can be used by [Interfaces](Interfaces) or any other custom code running on the gateway.

Using _pTypical(node, slot)_ and _pOutput(node, slot)_ considering that _node_ number _0_ is the Gateway itself, and all the other nodes are in the same order has seen in [SoulissApp](SoulissApp) or defined in the Gateway using _Souliss_SetRemoteAddress()_ or or _SetAsPeerNode()_.  

If you are running Souliss Alpha 6 or lower you need to add manually the following _defines_ at top of your sketch.

```C
#define	pTYP			MaCaco_P_TYP_s
#define	pOUT			MaCaco_P_OUT_s
#define	pTypical(node,slot)	memory_map[pTYP+slot+(node*MaCaco_NODES*MaCaco_SLOT)]
#define	pOutput(node,slot)	memory_map[pOUT+slot+(node*MaCaco_NODES*MaCaco_SLOT)]
```

# LastIn Mode #

The LastIn Mode is a functionality available on Gateway nodes that store the last incoming data and offer it for further processing via Interfaces. It suits the needs of event-based (rather than polling) interfaces. 

Using the LastIn Mode there is a lower RAM usage if compared to Persistance one

As rule the increase of RAM can be calculated as
```C
_increasedRAM_ # 2 * MaCaco_NODES + 2 * MaCaco_SLOT * MaCaco_L_BUFSIZE
```

As per default configuration the number of data frames stored (MaCaco_L_BUFSIZE) is set at value 3.

(Nodes, Slot) | Increase in RAM
--- | ---
30, 35 | 330 bytes
45, 24 | 234 bytes
70, 4 | 164 bytes
8, 10 | 76 bytes