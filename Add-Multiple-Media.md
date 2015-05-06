# Introduction

A unique feature with Souliss is the automatic handling of multiple communication media, as example you can have a node with an Ethernet interface and want to use it also the USART to RS485 (or any other one) with it or enable a range extender for wireless node.

There are several ways to have a node with multiple interfaces, that depends on the features that you are looking for, an extensive detail is available in [Supported Network Architectures](Supported Network Architectures).

## Multiple Communication Media

The _SetAddress_ shall be used many times as the number of interfaces that needs to be used.

```C
void SetAddress(U16 addr, U16 subnetmask, U16 mysupernode);
```

In this case you just need to define multiple address for this node and select the proper compiling options.

An example with Ethernet and USART node will result in,
```C
SetAddress(0x0011, 0xFF00, 0x0000);  // Ethernet
SetAddress(0xCE01, 0xFF00, 0x0000);  // USART
```

Note that address are restricted as per following table, more details are available [Supported Network Architectures](Supported Network Architectures),

| Media | Range Start |  Range End |
|---|---|---|
| M1 – UDP/IP  |  0x0000 | 0x00FF |
| M1 – UDP/IP in User Mode | 0x0100 | 0x64FF |
| M2 - 2.4 GHz IEEE 802.15.4 | 0x6500 | 0xAAFF |
| M3 – UDP/IP Broadcast | 0xAB00 | 0xBBFF |
| M4 – Not Used | 0xBC00 | 0xCCFF |
| M5 – USART | 0xCE00 | 0xDFFF |

### Route frames to extend the listening range

For wireless based nodes you may need to extend the listening range, so that a node repeat a frame that has destination a node far to be reached directly by the sender. In this case is enough to define the nodes over different subnets, since is assumed that nodes in different subnets are not in the listening range.

As example, having nodes defined as:

| Node | Address / Subnet / SuperNode | Description |
| --- | --- | --- |
| Node 1 | 0x6501 / 0xFF00 / 0x0000 | SuperNode in subnet 0x6501 |
| Node 2 | 0x6601 / 0xFF00 / 0x0000 | SuperNode in subnet 0x6601 |
| Node 3 | 0x6602 / 0xFF00 / 0x6601 | Out of Node 1 listening range |

In this case Node 3 is out of listening range of Node 1, so it will route its frames through Node 2 that acts as a wireless range extender as its in between Node 1 and Node 3. The nodes 1 and 2 shall be configured as SuperNode.

In case of multiple nodes ensure that VNET_SUPERNODE option is active on the bridge node, adding ```#include "conf/SuperNode.h"``` at begin of your sketch, this will enable routing capability in that node.

An example is available [here](example Radio range extender).

## Multi-hop routing configuration

The previous cases address cases where data shall move over no more than one bridging node, in that case the framework is able to transfer data without additional instruction, is enough that VNET_SUPERNODE option is active on the bridge node, adding ```#include "conf/SuperNode.h"``` at begin of your sketch, this will enable routing capability in that node.

In some cases you may have more than one hop between nodes and this require an additional configuration. Basically the node itself doesn't know the communication path, so this shall be specified manually using

```C
U8 SetRoutingTable(U16 dest_path, U16 src_path, U8 index)
```
where the _src_path_ is the subnet to be reached and _dest_path_ is the node to route the frame.

Lets consider to have three nodes as before, but the gateway is not the Ethernet only node
* A bridge node, with Ethernet and USART/RS485 (Ethernet vNet address 0x0012, USART vNet address 0xCE01)
* A node with USART/RS485 only (USART vNet address 0xCE02)
* A gateway node with Ethernet only (Ethernet vNet address 0x0011)

The gateway node cannot compute directly which is the path to communicate with the USART node. Using the RoutingTable you can specify which node shall be used by the gateway to bridge data to the RS485 network.

As example, bridging the 0xCE00 network through node 0x0012 is 
```C
U8 SetRoutingTable(0x0012, 0xCE00, 0);
```

Applying this rule to the gateway will force it to send data to 0xCE00 network through 0x0012.

### Automatic path detection

Using the ```SetRoutingTable``` specify the network structure to nodes and gives the required information to reach nodes within the network, as option nodes can declare them-self and this allow the SuperNodes to create automatically the entries in the routing table.

Use the ```START_PeerJoin();``` in the *FAST* phases of *loop()* will let the node broadcast a *join* frame till it will receive a subscription from the [Gateway](Gateway), the same broadcast frame is used by all SuperNode to understand where the node is located in the network and the path to reach it.
In order to refresh periodically the routing table of SuperNodes the use of ```SLOW_PeerJoin();``` in the *SLOW* phases of *loop()* is required.