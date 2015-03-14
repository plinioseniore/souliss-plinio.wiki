# Introduction #

An HTML/XML interface can be added to Souliss' sketch, this is a polling based and works either with or without [Persistance](Gateway) mode active. It can be used with every external interface that allow the parsing of the HTTP/XML data.

```C
/**************b************************************************************/
/*!
Select the interfaces for data retrieving, those can be used either on gateway or peer nodes.
	
Value
0x00        No selection (Default)
0x01	    HTTP Command Parser
0x02	    Polling based HTTP XML Interface
0x03	    Event-driven UDP XML Interface
0x04	    Modbus TCP/IP
0x05	    Modbus RTU	
*/
/**************************************************************************/
#if(QC_ENABLE && !defined(INTERFACE_INSKETCH))
#	define	QC_INTERFACE		0x02
#endif
```

In the QuickConfiguration file you need to select the HTTP XML Interface option (or using [inSketch](inSketch)). It can provide data from the whole network enabling the [Persistance](Gateway) mode.

## Application Programming Interface ##

Once activated in the QuickConfiguration, you need to add the Init and Interface API to your sketch

In the _setup()_ after the _Set_ of the typical logic used in the sketch
```C
void XMLSERVERInit(U8 *memory_map);
```

In the _loop()_ into a _FAST_ phase that runs as [Souliss API](Souliss API)
```C
void XMLSERVERInterface(U8 *memory_map);
```

## Interaction ##

The following HTTP GET request are accepted:
* GET /typicals?id=_id_num_
* GET /status?id=_id_num_
* GET /force?id=_id_num_&slot=_slot_num_&val=_val_num_
* GET /force?typ=_typ_val_&val=_val_num_


The response is always an HTTP OK 200 followed by the XML:
```HTTP
<id_n_><s_m_>_val_</s_m_><s_m+1_>_val_</s_m+1_>...<s_nodes_>_val_</s_nodes_></id_n_>
```

### Examples ###

Some examples of valid URLs and response for a Gateway node with Persistance mode active and IP address 192.168.1.17

```HTTP
Request typical logic data definition, node 0
http://192.168.1.17/typicals?id=0
<id0><s0>21</s0><s1>11</s1></id0>
```

```HTTP
Request typical logic data definition, node 1
http://192.168.1.17/typicals?id=1
<id1><s0>11</s0><s1>11</s1><s2>11</s2><s3>11</s3></id1>
```

```HTTP
Request actual state and then force the first logic, for node 0
http://192.168.1.17/status?id=0
<id0><s0>0</s0><s1>0</s1></id0>
http://192.168.1.17/force?id=0&slot=0&val=1
http://192.168.1.17/status?id=0
<id0><s0>1</s0><s1>0</s1></id0>
```

```HTTP
Request actual state and then force the first logic, for node 1
http://192.168.1.17/status?id=1
<id1><s0>0</s0><s1>0</s1><s2>0</s2><s3>0</s3></id1>
http://192.168.1.17/force?id=0&slot=0&val=1
http://192.168.1.17/status?id=1
<id1><s0>0</s0><s1>0</s1><s2>0</s2><s3>0</s3></id1
```

```HTTP
A request for a node that hasn't been connected
http://192.168.1.17/status?id=2
<id2></id2>
```

```C
Set Brightness intensity for T19 typical
At slot 0 we have a T19. This command will set the brightness at 150
http://192.168.1.17/force?id=1?slot=0?val=34,150

NB. All command and value, must send in decimal. SET command are 0x22 # 34 dec
	command and value must be comma separated
```
## Hardware Compatiblity ##

The HTTP/XML interface runs either on Ethernet boards with embedded TCP/IP support or boards with uIP software TCP/IP stack. In most of the cases this interface cannot run over a standard ATmega328 microcontroller for either short availability of RAM and FLASH.

There are several cases, a summary is reported in the following table:

| (Nodes, Slot) | Persistance Mode Enabled | Persistance Mode Disabled |
|---|---|---|
| Default (45, 24) | Not supported | Supported |
| Small (8, 10) | Supported | Supported |
_Microcontroller ATmega328 with embedded TCP/IP stack_


| (Nodes, Slot) | Persistance Mode Enabled | Persistance Mode Disabled |
|---|---|---|
| Default (45, 24) | Not supported | Not supported |
| Small (8, 10) | Not supported | Not supported |
_Microcontroller ATmega328 with software TCP/IP stack_


| (Nodes, Slot) | Persistance Mode Enabled | Persistance Mode Disabled |
|---|---|---|
| Default (45, 24) | Supported | Supported |
| Small (8, 10) | Supported | Supported |
_Microcontroller ATmega2560 with embedded or software TCP/IP stack_

The RAM and FLASH usage is increased either due [Persistance](Gateway) mode and the needs of the Interface itself.