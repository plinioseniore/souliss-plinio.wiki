# Introduction #

An HTTP Interface is designed to allow any HTTP enabled device to send command via simple GET request, in most of the cases any application that is able to call an URL (webpage) is able to control the node via this interface.

Mostly this is used with application related to NFC tags or scheduler like Tasker. It use the same syntax of [HTTP/XML](openHABInterface) Interface but has a lower RAM and FLASH consumption and runs on all supported boards.

## Configuration of the node for HTTP ##

As usual the use of the HTTP parser shall be declared in the [Quick Configuration](Quick Configuration) file before compile and load the code

```C
/**************************************************************************/
/*!
Select the interfaces for data retrieving, those can be used either on gateway or peer nodes.
        
Value
0x00        No selection (Default)
0x01        HTTP Command Parser
0x02        openHAB HTTP XML Interface
0x03        openHAB UDP XML Interface           
*/
/**************************************************************************/
#if(QC_ENABLE && !defined(INTERFACE_INSKETCH))
#       define  QC_INTERFACE            0x01
#endif
```

In the QuickConfiguration file you need to select the HTTP Command Parser Interface option (or using [inSketch](inSketch)). 

## Application Programming Interface ##

Once activated in the QuickConfiguration, you need to add the Init and Interface API to your sketch

In the _loop()_ into a _FAST_ phase that runs as [Souliss_CommunicationData()](SoulissAPI)
```C
void HTTPServer(U8 *memory_map);
```

## Interaction ##

The following HTTP GET request are accepted:
* GET /typicals?id=_id_num_
* GET /status?id=_id_num_
* GET /force?id=_id_num_&slot=_slot_num_&val=_val_num_
* GET /force?typ=_typ_val_&val=_val_num_

The response is always an HTTP OK 200 followed by the XML:
```C
<id_n_><s_m_>_val_</s_m_><s_m+1_>_val_</s_m+1_>...<s_nodes_>_val_</s_nodes_></id_n_>
```

### Examples ###

Some examples of valid URLs and response for a Gateway node with Persistance mode active and IP address 192.168.1.17

```C
Request typical logic data definition, node 0
http://192.168.1.17/typicals?id=0
<id0><s0>21</s0><s1>11</s1></id0>
```

```C
Request typical logic data definition, node 1
http://192.168.1.17/typicals?id=1
<id1><s0>11</s0><s1>11</s1><s2>11</s2><s3>11</s3></id1>
```

```C
Request actual state and then force the first logic, for node 0
http://192.168.1.17/status?id=0
<id0><s0>0</s0><s1>0</s1></id0>
http://192.168.1.17/force?id=0&slot=0&val=1
http://192.168.1.17/status?id=0
<id0><s0>1</s0><s1>0</s1></id0>
```

```C
Request actual state and then force the first logic, for node 1
http://192.168.1.17/status?id=1
<id1><s0>0</s0><s1>0</s1><s2>0</s2><s3>0</s3></id1>
http://192.168.1.17/force?id=0&slot=0&val=1
http://192.168.1.17/status?id=1
<id1><s0>0</s0><s1>0</s1><s2>0</s2><s3>0</s3></id1
```

```C
A request for a node that hasn't been connected
http://192.168.1.17/status?id=2
<id2></id2>
```