# Introduction

*Arduino based Distributed Networking Framework for Smart Homes and IoT*

*Souliss* is an open-source project that collects code and people with common interest in the field of SmartHome and Internet of Things. It's designed to be light and scalable, runs across multiple nodes and communication media.
You can use Souliss to build an entire home automation system based on Ethernet and RS485, create your own ZigBee-like wireless intelligent devices or simply to open your garage door from your Android smartphone.

The wiki contains all the information needed to setup a Souliss network, it include details on supported architectures and implementations.

## Brief about Souliss

Souliss is build over three layers that builds a complete network of nodes with distributed logics and functionality, all nodes can exchange data in peer-to-peer and there is no need for a central node that coordinate logics and communications.

If you already have a [compatible board](Supported Hardware Platform), you can start from any of the [Examples](Examples)

Thanks to its scalable structure, the functionality of Souliss can be moved over different nodes or merged on a single one, the best solution can be oriented to the network size and requirements.

![](https://lh3.googleusercontent.com/-kRMZdBxN1H0/UX2iDCxVHPI/AAAAAAAAARw/kutVZ8TrDJ0/s800/Souliss%2520Overview.png)

## Souliss Layers ##

A flexible installation is a simple goal thanks to the implementation build in layers. From the user point of view, these layers are not directly used, because are embedded into the Souliss API. 

### vNet ###

Communication runs over vNet, it build a virtual flat network, carrying out bridging and routing over different communication media (wired and wireless) at a lower level, without require any special setup of your own network.

vNet include drivers for many transceiver and potentially runs over all media controllers even if they hasn't a collision detection mechanism.

### MaCaco ###

Is an event-based and stateless protocol, is binary and tiny and allows peer to peer communication between nodes. Is implemented also in the Android application giving a straightforward connection, the event-based mechanism save battery and offer fast interaction.

### Logics and Interfaces ###

Things handling (lights, windows, gate, ...) is build as _typical_, a set of pre-configured logics that has also an available interface in the [SoulissApp Android application](SoulissApp) and [openHAB](openHAB_native). All nodes can provide a list of _typical_ used in it. Read [Data Structure](Data Structure) page to know more.

Data from the Souliss network can be retrieved using [Interfaces](Interfaces), a collection of protocols for data transfer designed to integrate Souliss with other devices or user interfaces.

## Souliss Hardware ##

There are several platforms available that can run Souliss, all are based on AVR microcontrollers and has different transceiver of I/O extension. Have a look to the [Supported Hardware Platform](Supported Hardware Platform).

## Getting Started with Souliss ##

* [Supported Hardware Platform](Supported Hardware Platform)
* [Load Souliss on your Nodes](Getting Started with Souliss)
* [Step by step with screenshots](Your First Upload)
* [Examples](Examples)
* [SoulissAPI](SoulissAPI)
* [Data Structure](Data Structure)
* [Community](Community)

## Getting Started with Souliss Android Application ##
* [Souliss over Android](SoulissApp)

## Interfaces ##
* [Interfaces](Interfaces)
* [Interact via Modbus TCP](InteractModbus)
* [Interact via Modbus RTU](InteractModbus)
* [Interact via HTTP (Commands only)](InteractHTTP)

## Advanced Configuration and Customization ##
* [Data Structure for Interaction](Data Structure)
* [Supported Network Architectures](Supported Network Architectures)

## Troubleshooting ##
* [Data Sniffing](Data Sniffing)
* [Troubleshoot SoulissApp](TroubleshootSoulissApp)