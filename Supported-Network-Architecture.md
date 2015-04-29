# Supported Network Architectures 

Souliss communication between nodes is based on vNet, a network virtualization layer that provides a single set of APIs across different communication interfaces, including routing and bridging functionalities between nodes. Frames that involve different communication interfaces or wireless extension over the listening range are routed and bridged automatically without any action on the application side, creating a network of devices running over different communication medias and connected together.

From the network point of view, vNet offers functionalities that are placed at Layer 3 of the ISO/OSI model without using full broadcast at Layer 2. This technique builds up a sort of Layer 2.5 useful for low performance/consume devices like tiny microcontroller with a few thousand bytes of RAM.

## Why a Layer 2.5 
If you are interested in more details about the design idea behind vNet, these few words should give a better understanding, if not interested skip this.

Building a complete Layer 2 / Layer 3 stack needs a discovering protocol (an example is ARP) to detect the communication path at Layer 2, in case of Ethernet network the use of hubs/switches with ARP is used to find the communication path. These two devices are basically the two approaches for that discovery:

* In case of Ethernet HUB all frames are broadcasted over the Layer 2, every node in the network records for each IP address of interest the relevant MAC address obtained via ARP.

* In case of Ethernet Switch frames are redirected directly and broadcasted only if the MAC address is not know at the switch, so the switch use the ARP requests to record a communication path. The network nodes are still requested to record relevant MAC
addresses of their interest.

If we move this concept to a distributed network, like a wireless one without a central device, the facility provided by hub or switches must become distributed over the nodes; this is basically the concept behind the **mesh networks**.

The mesh network are quite complicated and cannot run on microcontrollers with few thounsand bytes of RAM. This is the reason for a Layer 2.5, that discovers the network path at the address level (that is Layer 3 prerogative for IP networks) with a local geographical distribution (that is a Layer 2 prerogrative, for example LANs).

## Peer to Peer Network 

vNet is intended as a software layer for peer-to-peer communications, so all the drivers for the available communication media are forced as peer-to-peer. There is no concept of server/client, master/slave or similar. The applications on the top of vNet can use out of peer-to-peer its own server/client, master/slave or similar modality.

In vNet a total of five drivers can be attached, with three of them included in the base distribution. A suitable driver shall include its own addressing and filtering rules, and work in peer-to-peer environment.

### Supported Network Architectures  

Basically vNet works with all the architectures that you can have on supported medias, even if the configuration may require different configurations based on the number of nodes and their interconnections.

#### Single Media Network  

A network is defined as *Single Media* if all nodes use the same communication media interface,  in this case the vNet layer is just a go-through between the APIs and the media drivers.

#### Bridged Network 

A network is defined *Bridged* if there is more than one communication media interface and data needs to be shared within nodes using different communication interfaces. A bridge node has two or more communication interfaces and vNet cares of the bridging between them. More than one bridge can be used in one network.

All the nodes can communicate directly with nodes on the same communication interface, frames are bridged when the destination is a node with a different interface. Each interface has an address range, so from that address we know which interface is refereed to.
A node can act as a bridge if it's defined as *Super Node* in the compiling options.

#### Routed Network 

A network is defined *Routed* if there are nodes sharing the same communication interface but they are not able (or shall not) communicate directly. As instance, two wireless node that are out of the listening range need a middle node to route frames.
The routing path can be identified automatically based on the addressing or may require definition of routing tables in case of more complex networks.

A node can act as router if is defined as *Super Node* in the compiling options.

#### Mixed Routed and Bridged Network 

A network is bridged and routed, if there is more than one communication media interface and data need to be shared within nodes using different communication interfaces; furthermore within one or more media is required a routing of frames to extend the listening range. This combination leads to the most powerful Souliss deployment, where packets flow in a p2p environment and are transparently delivered.

## Network Configuration Rules 

Bridging and routing facility are provided assuming the use of simple network configuration rules, these allow a node to identify how bridge or route a message and if these actions are required without additional configuration.

## Addressing Rules 

The addressing rules used for vNet are mainly the same of IPv4 with one difference, the length of the address. In vNet are used only two bytes (instead of 4 bytes as in IPv4).

Furthermore, in vNet the addresses are split by media, this make easy identify which media has to be used for the communication.
In the following table are shown the available ranges for all the media, the code support up to five different media (more can be added). A comparison of an address with these ranges is used to find out the media of the relevant address.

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

Multicast address are between 0xFF01 up to 0xFCFF, rather the broadcast addresses are 0xFDFF (non rebroadcastable) is 0xFFFF. For all media, the first address in the subnet is the subnet address it self and the last is the broadcast one.

Each media has an associated subnet mask, using a bit-wise AND between address and subnet mask, is obtained the subnet of the device. The subnet mask is fixed for M1 medias as 0x0000 and is user configurable for others, using 0xFF00 as default. Some configuration may request fixed subnet mask.

## Address Translation 

The address translation is carried out in the vNet layer when the used communication interface has addressing rules that doesn't allow a direct use of the vNet address into the interface.

In the actual release of vNet an address translation is provided for IPv4 based devices that require a 4 byte address instead of the 2 byte address of vNet. From a math point of view, this translation cannot be unique, so some bytes should be forced using a “Base IP Address”. The IPv4 address is obtained with a bit-wise adding of the “Base IP Address” and the vNet address. Due to the address translation, IP based vNet frames couldn't go out of their own IP Subnet via IP routing or NATting.

An additional address translation mode called “User Mode” is available for devices that require operation behind a NAT, the “User Mode” is build for user interfaces that shall access the vNet network from the internet and not only the home network LAN. When using the “User Mode” the IP address is saved for next communication, this mode require a first connection from the user interface to the board in order to allow the IP address recording, is not allowed the use of “User Mode” between the boards because doesn't allow a full peer-to-peer.

## Routing and Bridging Rules 

Each communication interface has an its own subnet mask and is part of the relevant subnet. A bit-wise AND operation between the address and the subnet mask give the subnet address.

Device within the same subnet must be in listening range, the concept of listening range should be referred to the communication media that are used for the device. As instance, for device that use wireless communication a listening range is the area where the radio are able to send and receive message; for device that use a wired or wireless Ethernet a listening range is the switched/routed LAN network and the bridging is not requested.

A frame that has a destination out of the own subnet, is sent to a device with routing and/or bridging capability. In this case this device is called Super Node (different from the IP Gateway) that will bridge or route the message. In the configuration of each node is specified the own Super Node address.

A device compiled as Super Node is able to route and/or bridge frames without additional configurations, the output path for a routed or bridged frame is evaluated assuming the followings:

* All devices share the same subnet mask,
* Each subnet has a Super Node with address “subn & 0x0001”.
 
If these requirement are not meet, the routing and bridging tables 
allow frame routing via preferred paths or not standard addressing,
these are configured into routing and bridging tables.

## IP Based vNet and Standard TCP/IP Connections##

The vNet IP connectivity is based on UDP/IP frames using port 230 (in/out) and 23000 (out to User Mode devices) and cannot be used for other communications. In vNet are available API for bulding standard TCP/IP connection external to the vNet layer it self.

In case of software IP stack for each new connection is required an additional handler.