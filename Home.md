# Introduction

*Arduino based Distributed Networking Framework for Smart Homes and IoT*

*Souliss* is an open-source project that collects code and people with common interest in the field of SmartHome and Internet of Things. It's designed to be light and scalable, runs across multiple nodes and communication media.
You can use Souliss to build an entire home automation system based on Ethernet and RS485, create your own ZigBee-like wireless intelligent devices or simply to open your garage door from your Android smartphone.

The wiki contains all the information needed to setup a Souliss network, it include details on supported architectures and implementations.

## Brief about Souliss

Souliss is build over three layers that builds a complete network of nodes with distributed logics and functionality, all nodes can exchange data in peer-to-peer and there is no need for a central node that coordinate logic and communications.

If you already have a [compatible board](Supported Hardware Platform), you can start from any of the [Examples](Examples)

Thanks to its scalable structure, the functionality of Souliss can be moved over different nodes or merged on a single one, the best solution can be oriented to the network size and requirements.

## Network Architecture and User Interfaces

You can define an architecture that mix different communication media like Ethernet, Wireless point-to-point and RS485 as per your needs having all the data reported to a [Gateway](Gateway) node that acts as collector of data for [user interface](User Interfaces) like [SoulissApp](SoulissApp) Android application or [openHAB](openHAB Binding).

You can start from a single Ethernet node as [Gateway](Gateway) adding other nodes time by time.

### Logics and Interfaces

Every node runs a set of user defined [logic](Typicals) (aka Typicals), these offer a common way of interacting with the [user interface](User Interfaces), reducing the configuration effort and increasing the standardization between nodes. 

Data are not by default stored in the [Gateway](Gateway) that acts as pass-through, if required you can setup the [Interfaces](Interfaces), a collection of protocols for data transfer designed to integrate Souliss with other devices.

## Souliss Hardware

There are several platforms available that can run Souliss, all are based on AVR microcontrollers and has different transceiver of I/O extension. Have a look to the [Supported Hardware Platform](Supported Hardware Platform).

## Getting Started with Souliss

If you are new to the Arduino world and its IDE, follow the [first upload](Your First Upload) and [getting started](Getting Started with Souliss) guide.

The [examples](Examples) are the best starting point, start from an [Ethernet](https://github.com/souliss/souliss/tree/friariello/examples/ethernet) node. Consider that you always need to [configure](Framework Configuration) the framework in order to specify the hardware platform and the option to enable.

* [Supported Hardware Platform](Supported Hardware Platform)
* [Load Souliss on your Nodes](Getting Started with Souliss)
* [Step by step with screenshots](Your First Upload)
* [Examples](Examples)
* [SoulissAPI](SoulissAPI)
* [Data Structure](Data Structure)
* [Community](Community)

## Getting Started with Souliss Android Application

The [Android application](SoulissApp) is your interface to the network.

* [SoulissApp](SoulissApp)

## Next step

Once you are ready to learn more, the following topic will be of interest

### Advanced Configuration and Customization
* [Data Structure for Interaction](Data Structure)
* [Supported Network Architectures](Supported Network Architectures)

### Troubleshooting
* [Data Sniffing](Data Sniffing)
* [Troubleshoot SoulissApp](TroubleshootSoulissApp)