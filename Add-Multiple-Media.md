# MOST OF THE CONTENTS ARE WRONG

# Introduction

A unique feature with Souliss is the automatic handling of multiple communication media, as example you can have a node with an Ethernet interface and want to use it also the USART to RS485 (or any other one) with it or enable a range extender for wireless node.

There are several ways to have a node with multiple interfaces, that depends on the features that you are looking for, an extensive detail is available in [Supported Network Architectures](Supported Network Architectures).

## Multiple Communication Media

The _SetAddress_ shall be used many times as the number of interfaces that needs to be used.

```C
void SetAddress(U16 addr, U16 subnetmask, U16 mysupernode);
```

### Bridging communication media

### Route frames to extend the listening range

For wireless based nodes you may need to extend the listening range, so that a node repeat a frame that has destination a node far to be reached directly by the sender. In this case is enough to define the nodes over different subnets, since is assumed that nodes in different subnets are not in the listening range.

As example, having nodes defined as:

| Node | Address / Subnet / SuperNode | Description |
| --- | --- | --- |
| Node 1 | 0x6501 / 0xFF00 / 0x0000 | SuperNode in subnet 0x6501 |
| Node 2 | 0x6601 / 0xFF00 / 0x0000 | SuperNode in subnet 0x6601 |
| Node 3 | 0x6602 / 0xFF00 / 0x6601 | Out of Node 1 listening range |

In this case Node 3 is out of listening range of Node 1, so it will route its frames through Node 2 that acts as a wireless range extender as its in between Node 1 and Node 3. The nodes 1 and 2 shall be configured as SuperNode.

An example is available [here](example Radio range extender).

##


## Simple Bridge to User Interface

The most often used case is the bridge to the user interface, is the case of a node that acts a gateway (collects data from other nodes) and makes them available to the user interface (as [SoulissApp](SoulissApp) or others Interfaces) all media are handled by the gateway itself.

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

A node intended to bridge different media, shall always have the first available address in the subnet, so for USART any of the 0xCE01, 0xCF01, 0xD001 and so on are available. This doesn't apply to Ethernet communication media, since they never needs to be bridged.

All the other nodes using USART will have addresses in the range 0xCE02 to 0xCEFE, sharing the same subnet.

## Use the Bridge between nodes

This case is similar to the previous, but you are also supposing to have a direct connection between nodes with different communication media. Lets say that your network has three nodes:
* A gateway node with Ethernet only
* A bridge node, with Ethernet and USART
* A node with USART only


Your goal is to send a frame from the USART only to the Ethernet only node (or viceversa), that will need the bridge node to act.

In this case you have to ensure that VNET_SUPERNODE option is active on the bridge node, adding ```#include "conf/SuperNode.h"``` at begin of your sketch, this will enable routing capability in that node.

In the Ethernet node the init will looks like the following, resulting in a node with 0x0012 address that will bridge data through 0x0011 (the bridge) node,

```C
SetAddress(0x0012, 0xFF00, 0x0011);  // Ethernet
```

In the USART one similar the bridged is address on the USART side,
```C
SetAddress(0xCE02, 0xFF00, 0xCE01);  // Ethernet
```

At this time, a code like this on the USART side will turn the light on the slot _LIGHT_SLOT_ON_ETHERNET_NODE_ assigned on the Ethernet node.

```C
RemoteInput(0x012, _LIGHT_SLOT_ON_ETHERNET_NODE_, Souliss_T1n_OnCmd);
```

## Multi-hop routing configuration

The previous cases address cases where data shall move over no more than one bridging node, in that case the framework is able to transfer data without additional instruction.

In some cases you may have more than one hop between nodes and this require an additional configuration. Basically the node itself doesn't know the communication path, so this shall be specified manually using

```C
U8 SetRoutingTable(U16 dest_path, U16 src_path, U8 index)
```
where the _src_path_ is the subnet to be reached and _dest_path_ is the node to route the frame.

Lets consider to have three nodes as before, but the gateway is not the Ethernet only node
* A bridge node, with Ethernet and USART
* A node with USART only
* A gateway node with Ethernet only

The gateway node node to get data from the USART only one, but it cannot compute directly which is the path to follow. Using the RoutingTable you can specify which other Ethernet node shall be addressed as brdige.

### Automatic path detection

Using the ```SetRoutingTable``` specify the network structure to nodes and gives the required information to reach nodes within the network, as option nodes can declare them-self and this allow the SuperNodes to create automatically the entries in the routing table.

Use the ```START_PeerJoin();``` in the *FAST* phases of *loop()* will let the node broadcast a *join* frame till it will receive a subscription from the [Gateway](Gateway), the same broadcast frame is used by all SuperNode to understand where the node is located in the network and the path to reach it.
In order to refresh periodically the routing table of SuperNodes the use of ```SLOW_PeerJoin();``` in the *SLOW* phases of *loop()* is required.