# Introduction

Capture data over an Ethernet network may require some tricks in order to *bypass the non-broadcasting behavior* of some Ethernet Switches. Generally a switch directs incoming frames on selected ports, this is based on destination MAC address.

In this way an user connected on the LAN isn't in the "listening range" and cannot capture data that are directed to other in the network.


## Why Capture Data

Data capture is useful for debugging and troubleshooting, a common case is missing connection to Souliss while relaying on connection that goes through NAT. Another example could be [SoulissApp](SoulissApp) not receiving data when you don't know the point of failure.
 
## Data Capture Architectures

Lets consider the following case: you would capture data between your Android device and a Souliss board, the Android device is connected using a mobile connection and the board is on your local LAN connected via a router to the internet.

To access the data stream between Android and Souliss you need an architecture similar to the one shown below, bridging !WiFi and LAN adapters. This solution uses your PC as a bridge between the !WiFi network (connected to Internet) and Souliss. No special IP setup are required in this case.

![](https://lh3.googleusercontent.com/-awFe718OvZE/Ua-zlJ6PUHI/AAAAAAAAAeg/A8S7wjrcYYw/s800/CaptureArchitecture.png)

Running a capture software like WireShark let you sniff incoming and outgoing data from your PC, so you have full access to the stream. Souliss packets travel on UDP ports 230 (to boards) and 23000 (to Android)

![](https://lh3.googleusercontent.com/-u5EcmG0F5i0/Ua-zlJs7yEI/AAAAAAAAAec/gPj_iN-VbcY/s800/Catpure.png)

### Other Data Capture Architectures

There are other ways to get the data stream, for example you can use an Ethernet Hub as a _man in the middle_ device between the router and Souliss. The hub could forward all incoming traffic to all ports, connecting the PC on the hub, there is full access to the data stream.

Additionally some switches (not the one designed for home using) allow data mirroring on a selected port.

## vNet over UDP/IP

The data stream uses *port 230* (and 23000 as Android listening) over UDP frames, a filter by UDP and port lets identify the stream. The source and destination ports may be masqueraded if data goes through a NAT, based on the sniffing point.

## Snifing directly the Android traffic

The procedure explained before basically put a Personal Computer acting as bridge to the wireless network for your Souliss Gateway board. The traffic to your board is then available in the wireshark capture, but as alternative you can directly sniff traffic on your Android device.

### Get an PNCAP on Android

You can look "wireshark" on GooglePlay and use several application, that generally require roots requirements. The result is a capture file that can be read on your computer using Wireshark.