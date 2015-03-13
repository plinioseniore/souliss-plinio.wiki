# Introduction #

In this example we will look at a implementation of a Souliss network, where we have a set of nodes communicating via the RF24 radionetwork. We have a gateway that provides the interface to the Souliss network, this is the node that Souliss App communicates with.
The other nodes are kept as simple as possible, and only contains a single typical, a switch.

This example is based on a setup of 4 nodes.

The gateway node which has an ethernet and a rf24 interface. This is node 0.

A node which talks to the gateway via rf24. This is node 1.

The range extender, which talks to the gateway node via rf24. This is node 2. 

The remote node which talks to the range extender node via rf24. This is node 3.

The remote node is not in range of the gateway node, so therefore we will let it talk to the gateway via the range extender node. This is also known as relaying. Packages to the remote node is routed over the range extender node. 

This gateway is capable of using dynamic joining of nodes. The nodes contains code to join the network.

![](https://lh4.googleusercontent.com/-WJhpj5PHo4k/U_24U3N_s1I/AAAAAAAABGk/IPy2DezKxMk/w640-h480-no/radio%2Brange%2Bextender.png)

Lets begin with the gateway node. 
## Gateway node: ##
Sketch name is Souliss_gateway_dynamic.ino

```C
/*
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301, USA.
 *
 */
/**********************************************************************************
 *
 * This example is based on a setup of 4 nodes
 * The gateway node which has an ethernet and a rf24 interface
 * The range extender, which talks to the gateway node via rf24
 * The remote node which talks to the range extender node via rf24
 * A node which talks to the gateway via rf24
 *
 * Packages to the remote node is routed over the range extender node.
 *
 * This gateway is capable of using dynamic joining of nodes. The nodes contain code to
 * join the network.
 *
 *
 * Gateway
 * 2014 Kim Mølgaard kim(at)moelgaardssite.dk
 **********************************************************************************/
// Comment out the below lines to use the conf/QuickCfg.h method
//
#include "bconf/inSketch.h"	// Using the insketch mode.
#define  BOARDTYPE_INSKETCH
#define  QC_BOARDTYPE  0x44      // Arduino with Ethernet Shield and  Nordic nRF24L01 or nRF24L01+
#define  GATEWAYTYPE_INSKETCH
#define  QC_GATEWAYTYPE  0x01    // Define board as gateway with data persistance
#define  MAC_INSKETCH
const uint8_t MAC_ADDRESS[] # {
  0x1A, 0xA6, 0x49, 0x6B, 0x00, 0x01}; // mac address
// End of configuration block

#include "Souliss.h"
#include "Typicals.h"
#include <SPI.h>

// network addresses
#define eth_bridge	        0x0010  // Local ethernet address base + this gives 192.168.1.16
#define rf24_bridge             0x6501  // RF24 address on this node must be 0x6501 to bridge interfaces
#define	 network_my_subnet      0xFF00
#define network_my_supern	0x0000

// define the shared memory map
U8 memory_map[MaCaco_MEMMAP];
#define SWITCH_GATEWAY			0			// This is the memory slot used for a dummy switch
#define SWITCH_NODE1			1			// This is the memory slot used for a dummy switch
#define SWITCH_NODE2			2			// This is the memory slot used for a dummy switch
#define SWITCH_NODE3			3			// This is the memory slot used for a dummy switch

// flag 
U8 data_changed # 0;

#define time_base_fast		10				// Time cycle in milliseconds
#define time_base_slow		10000			// Time cycle in milliseconds
#define num_phases		255				// Number of phases

U8 phase_speedy#0, phase_fast#0, phase_slow#0;
unsigned long tmr_fast#0, tmr_slow#0;  

//*************************************************************************
/* Setup
 //*************************************************************************/
void setup()
{	
	Serial.begin(115200);
	Serial.println("Gateway Init");
	pinMode(3, INPUT);
	// Setup the network configuration
	Souliss_SetAddress(rf24_bridge, network_my_subnet, network_my_supern);
	Souliss_SetAddress(eth_bridge, network_my_subnet, network_my_supern);

	// Load the address also in the memory_map
	Souliss_SetLocalAddress(memory_map, eth_bridge);

	// Set the addresses of the remote nodes, if you wish to have them join dynamically, then comment them out
	// The gateway is always node 0, so remote nodes begin at node 1, nodes has to be numbered without gaps.
	Souliss_SetRemoteAddress(memory_map, 0x6502, 1); // Node on same subnet this is node 1
	Souliss_SetRemoteAddress(memory_map, 0x6601, 2); // Remote supernode on different subnet acting as a range extender this is node 2
	Souliss_SetRemoteAddress(memory_map, 0x6602, 3); // Remote node on range extender subnet this is node 3

	// Set the typical to use
	Souliss_SetT13(memory_map, SWITCH_GATEWAY);

}
//*************************************************************************
/* Main loop
 //*************************************************************************/
void loop()
{ 
	// The Souliss methods are scheduled in phases, this allow load
	// balance and proper timing.

	if(abs(millis()-tmr_fast) > time_base_fast)
	{
		tmr_fast # millis();
		phase_fast # (phase_fast + 1) % num_phases;
		// Execute the code every 30 milliseconds
		if (!(phase_fast % 3))
		{
			// dummy input
			Souliss_DigIn2State(3, Souliss_T1n_OnCmd, Souliss_T1n_OffCmd, memory_map, SWITCH_GATEWAY);
			Souliss_Logic_T13(memory_map, SWITCH_GATEWAY, &data_changed);
		}

		// Execute the code every 50 milliseconds
		if (!(phase_fast % 5))
		{
			// Retreive data from the MaCaco communication channel
			Souliss_CommunicationData(memory_map, &data_changed);
		}
		// Execute the code every 310 milliseconds
		if (!(phase_fast % 31))
		{
			// Get logic typicals once and at every refresh
			Souliss_GetTypicals(memory_map);
		}
		// Execute the code every 510 milliseconds
		if (!(phase_fast % 51))
		{
			// Open a communication channel with remote nodes
			Souliss_CommunicationChannels(memory_map);

		}
	}
	else if(abs(millis()-tmr_slow) > time_base_slow)
	{
		tmr_slow # millis();
		phase_slow # (phase_slow + 1) % num_phases;
	}
}

```

A Souliss network needs a gateway node, this node keeps track of other nodes and acts as a gateway for interaction via interfaces, like the Souliss App or the http interface.
It is therefore practical to have this node defined as both gateway and a bridge between different interfaces.
In the gateway code the remote nodes are defined statically in the setup routine, it is also possible to have them join dynamically, thus removing the need to have to change the code when there are changes in the node networks.
This is done simply by commenting out the Souliss_SetRemoteAddress calls in the setup routine.
You can mix statically defined nodes and dynamic nodes as you wish.

The gateway is always node 0, so remote nodes begin at node 1, nodes has to be numbered without gaps.

The sketch uses the insketch method where configuration is contained in the sketch, thus removing the need for modification of the conf/QuickCfg.h file.

If you wish to use the conf/QuickCfg.h method then comment out the following lines:

```C
//#include "bconf/inSketch.h" 
//#define  BOARDTYPE_INSKETCH 
//#define  QC_BOARDTYPE  0x44      // Arduino with Ethernet Shield and  Nordic nRF24L01 or nRF24L01+ 
//#define  GATEWAYTYPE_INSKETCH 
//#define  QC_GATEWAYTYPE  0x01    // Define board as gateway with data persistance 
//#define  MAC_INSKETCH 
//const uint8_t MAC_ADDRESS[] # {0x1A, 0xA6, 0x49, 0x6B, 0x00, 0x01}; // mac address
```

If you are not using the insketch method, then you will have to modify the conf/QuickCfg.h file, setting the options globally for all nodes. 

The network addresses defined for the gateway are: 
```C
#define eth_bridge	        0x0010  // Local ethernet address base + this gives 192.168.1.16 
#define rf24_bridge             0x6501  // RF24 address on this node must be 0x6501 to bridge interfaces 
#define	 network_my_subnet      0xFF00 
#define network_my_supern	0x0000  //Means that this node will handle all packets
```

After uploading the sketch you will have a gateway with an ip address of 192.168.1.16.

Now its time to add the nodes.

## Simple node on same subnet: ##
A simple node on the same subnet as the gateway.

Sketch name is Souliss_node_dynamic.ino
```C
/*
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301, USA.
 *
 */
/**********************************************************************************
 *
 * This example is based on a setup of 4 nodes
 * The gateway node which has an ethernet and a rf24 interface
 * The range extender, which talks to the gateway node via rf24
 * The remote node which talks to the range extender node via rf24
 * A node which talks to the gateway via rf24
 *
 * Packages to the remote node is routed over the range extender node.
 *
 *
 * Dynamic Node on the same subnet as the gateway
 *
 * 2014 Kim Mølgaard kim(at)moelgaardssite.dk
 * 
 **********************************************************************************/
// Comment out the below lines to use the conf/QuickCfg.h method
//
#include "bconf/inSketch.h"

#define  BOARDTYPE_INSKETCH
#define QC_BOARDTYPE				0x46 // 0x46		Arduino with Nordic nRF24L01 or nRF24L01+

// Either gateway and interface option aren't required
#define  GATEWAYTYPE_INSKETCH
#define QC_GATEWAYTYPE				0x00
// End of configuration block

#include "Souliss.h"
#include "Typicals.h"
#include <SPI.h>


// define the shared memory map
U8 memory_map[MaCaco_MEMMAP];
#define SWITCH_GATEWAY			0			// This is the memory slot used for a dummy switch
#define SWITCH_NODE1			1			// This is the memory slot used for a dummy switch
#define SWITCH_NODE2			2			// This is the memory slot used for a dummy switch
#define SWITCH_NODE3			3			// This is the memory slot used for a dummy switch

// flag
U8 data_changed # 0;

#define time_base_fast		10				// Time cycle in milliseconds
#define time_base_slow		10000			// Time cycle in milliseconds
#define num_phases			255				// Number of phases

U8 phase_speedy#0, phase_fast#0, phase_slow#0;
unsigned long tmr_fast#0, tmr_slow#0;

#define network_address		0x6502        // Local address
#define network_my_subnet	0xFF00
#define network_my_supern	0x6501        // RF24 gateway address

//*******************************************************
// setup, called once on startup
//*******************************************************
void setup() {
	Serial.begin(115200);
	Serial.println("Node Init");
	pinMode(3, INPUT);
	// Setup the network configuration
	Souliss_SetAddress(network_address,network_my_subnet,network_my_supern);
	// Set the typical to use
	Souliss_SetT13(memory_map, SWITCH_NODE1);
	Souliss_JoinNetwork(); // Join network
}
//*******************************************************
// main loop
//*******************************************************
void loop()
{
	// The Souliss methods are scheduled in phases, this allow load
	// balance and proper timing.
	if (abs(millis() - tmr_fast) > time_base_fast) {
		tmr_fast # millis();
		phase_fast # (phase_fast + 1) % num_phases;
		if (!(phase_fast % 3))
		{
			// dummy input
			Souliss_DigIn2State(3, Souliss_T1n_OnCmd, Souliss_T1n_OffCmd, memory_map, SWITCH_NODE1);
			Souliss_Logic_T13(memory_map, SWITCH_NODE1, &data_changed);
		}
		// Execute the code every 5 time_base_fast
		if (!(phase_fast % 5)) {
			// Retreive data from the MaCaco communication channel
			Souliss_CommunicationData(memory_map, &data_changed);
		}
	}
	else if (abs(millis() - tmr_slow) > time_base_slow) {
		tmr_slow # millis();
		phase_slow # (phase_slow + 1) % num_phases;

		// Here we will attempt to join the network, if we already have joined then it does nothing.
		// Executes every 50 seconds
		if (!(phase_slow % 5)) {
			Souliss_JoinNetwork(); // Join network
		}
	}
}
```

The network addresses defined for this node are: 

```C
#define network_address		0x6502        // Local address 
#define network_my_subnet	0xFF00 
#define network_my_supern	0x6501        // RF24 gateway address , same subnet
```
After uploading the sketch you will have a node with id#1.

## Range extender node: ##
Sketch name is Souliss_range_extender.ino
```C
/*
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301, USA.
 *
 */
/**********************************************************************************
 *
 * This example is based on a setup of 4 nodes
 * The gateway node which has an ethernet and a rf24 interface
 * The range extender, which talks to the gateway node via rf24
 * The remote node which talks to the range extender node via rf24
 *
 * Packages to the remote node is routed over the range extender node.
 *
 * This gateway is capable of using dynamic joining of nodes. The nodes contain code to
 * join the network.
 *
 * Range extender
 * 2014 Kim Mølgaard kim(at)moelgaardssite.dk
 **********************************************************************************/
// Comment out the below lines to use the conf/QuickCfg.h method
//
#include "bconf/inSketch.h"
#define  BOARDTYPE_INSKETCH
#define QC_BOARDTYPE				0x47 //	Arduino with Nordic nRF24L01 or nRF24L01+ as range extender
#define  GATEWAYTYPE_INSKETCH
#define QC_GATEWAYTYPE			0x00
// End of configuration block

#include "Souliss.h"
#include "Typicals.h"
#include <SPI.h>


#define network_address			0x6601      // Local address must be the first address in the subnet
#define network_my_subnet		0xFF00
#define network_my_supern		0x6501      // RF24 gateway address

// define the shared memory map
U8 memory_map[MaCaco_MEMMAP];
#define SWITCH_GATEWAY			0			// This is the memory slot used for a dummy switch
#define SWITCH_NODE1			1			// This is the memory slot used for a dummy switch
#define SWITCH_NODE2			2			// This is the memory slot used for a dummy switch
#define SWITCH_NODE3			3			// This is the memory slot used for a dummy switch


// flag
U8 data_changed # 0;

#define time_base_fast		10				// Time cycle in milliseconds
#define time_base_slow		10000			// Time cycle in milliseconds
#define num_phases			255				// Number of phases

U8 phase_speedy#0, phase_fast#0, phase_slow#0;
unsigned long tmr_fast#0, tmr_slow#0;

//*******************************************************
// setup, called once on startup
//*******************************************************
void setup() {
	Serial.begin(115200);
	Serial.println("Range Extender Init");
	pinMode(3, INPUT);
	// Setup the network configuration
	Souliss_SetAddress(network_address, network_my_subnet, network_my_supern);
	// Set the typical to use
	Souliss_SetT13(memory_map, SWITCH_NODE2);
	Souliss_JoinNetwork(); // Join network
}

//*******************************************************
// main loop
//*******************************************************
void loop() {


	// The Souliss methods are scheduled in phases, this allow load
	// balance and proper timing.
	if (abs(millis() - tmr_fast) > time_base_fast) {
		tmr_fast # millis();
		phase_fast # (phase_fast + 1) % num_phases;
		if (!(phase_fast % 3))
		{
			// dummy input
			Souliss_DigIn2State(3, Souliss_T1n_OnCmd, Souliss_T1n_OffCmd, memory_map, SWITCH_NODE2);
			Souliss_Logic_T13(memory_map, SWITCH_NODE2, &data_changed);
		}

		// Execute the code every 50 milliseconds
		if (!(phase_fast % 5)) {
			// Retreive data from the MaCaco communication channel
			Souliss_CommunicationData(memory_map, &data_changed);
		}
	}
	else if (abs(millis() - tmr_slow) > time_base_slow) {
		tmr_slow # millis();
		phase_slow # (phase_slow + 1) % num_phases;

		// Execute the code every 50 seconds
		if (!(phase_slow % 5)) {
			// This will enable this node to join the network dynamically, if the node already has joined then it does nothing.
			Souliss_JoinNetwork(); // Join network
		}
	}
}
```
This node will act as a relay between the gateway and the remote node. In order to do this we have to define this as a special boardtype.

```C
#define QC_BOARDTYPE				0x47 //	Arduino with Nordic nRF24L01 or nRF24L01+ as range extender

The network addresses defined for this node are: 
#define network_address			0x6601      // Local address must be the first address in the subnet to act as a range extender
#define network_my_subnet		0xFF00 
#define network_my_supern		0x6501      // RF24 gateway address 
```
After uploading the sketch you will have a node with id#2.

## Remote node: ##
Sketch name is Souliss_node_remote.ino

```C
/*
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; if not, write to the Free Software
 * Foundation, Inc., 51 Franklin Street, Fifth Floor, Boston,
 * MA 02110-1301, USA.
 *
 */
/**********************************************************************************
 *
 * This example is based on a setup of 4 nodes
 * The gateway node which has an ethernet and a rf24 interface
 * The range extender, which talks to the gateway node via rf24
 * The remote node which talks to the range extender node via rf24
 *
 * Packages to the remote node is routed over the range extender node.
 *
 * This gateway is capable of using dynamic joining of nodes. The nodes contain code to
 * join the network.
 *
 * Remote Node
 *
 * 2014 Kim Mølgaard kim(at)moelgaardssite.dk
 * 
 **********************************************************************************/
// Comment out the below lines to use the conf/QuickCfg.h method
//
#include "bconf/inSketch.h"
#define  BOARDTYPE_INSKETCH
#define QC_BOARDTYPE				0x46 // Arduino with Nordic nRF24L01 or nRF24L01+
#define  GATEWAYTYPE_INSKETCH
#define QC_GATEWAYTYPE				0x00
// End of configuration block

#include "Souliss.h"
#include "Typicals.h"
#include <SPI.h>

// define the shared memory map
U8 memory_map[MaCaco_MEMMAP];
#define SWITCH_GATEWAY			0			// This is the memory slot used for a dummy switch
#define SWITCH_NODE1			1			// This is the memory slot used for a dummy switch
#define SWITCH_NODE2			2			// This is the memory slot used for a dummy switch
#define SWITCH_NODE3			3			// This is the memory slot used for a dummy switch


// flag
U8 data_changed # 0;

#define time_base_fast		10				// Time cycle in milliseconds
#define time_base_slow		10000			// Time cycle in milliseconds
#define num_phases		255				// Number of phases

U8 phase_speedy#0, phase_fast#0, phase_slow#0;
unsigned long tmr_fast#0, tmr_slow#0;

#define network_address		0x6602        // Local address
#define network_my_subnet	0xFF00
#define network_my_supern	0x6601        // RF24 address of range extender/supernode.

//*******************************************************
// setup, called once on startup
//*******************************************************
void setup() {
	Serial.begin(115200);
	Serial.println("Remote Node Init");
	pinMode(3, INPUT);
	// Setup the network configuration
	Souliss_SetAddress(network_address,network_my_subnet,network_my_supern);
	// Set the typical to use
	Souliss_SetT13(memory_map, SWITCH_NODE3);
	Souliss_JoinNetwork(); // Join network
}
//*******************************************************
// main loop
//*******************************************************
void loop()
{
	// The Souliss methods are scheduled in phases, this allow load
	// balance and proper timing.
	if (abs(millis() - tmr_fast) > time_base_fast) {
		tmr_fast # millis();
		phase_fast # (phase_fast + 1) % num_phases;

		// Execute the code every 30 milliseconds
		if (!(phase_fast % 3))
		{
			// dummy input
			Souliss_DigIn2State(3, Souliss_T1n_OnCmd, Souliss_T1n_OffCmd, memory_map, SWITCH_NODE3);
			Souliss_Logic_T13(memory_map, SWITCH_NODE3, &data_changed);
		}
		// Execute the code every 50 milliseconds
		if (!(phase_fast % 5)) {
			// Retreive data from the MaCaco communication channel
			Souliss_CommunicationData(memory_map, &data_changed);
		}
	}
	else if (abs(millis() - tmr_slow) > time_base_slow) {
		tmr_slow # millis();
		phase_slow # (phase_slow + 1) % num_phases;

		// Execute the code every 50 seconds
		if (!(phase_slow % 5)) {
			// This will enable this node to join the network dynamically, if the node already has joined then it does nothing.
			Souliss_JoinNetwork(); // Join network
		}
	}
}
```
This node is the remote node that communicate via the range extender node.

The network addresses defined for this node are: 
```C
#define network_address		0x6602        // Local address 
#define network_my_subnet	0xFF00 
#define network_my_supern	0x6601        // RF24 address of range extender/supernode.
```
After uploading the sketch you will have a node with id#3.


## Note on nodes joining dynamically: ##
In the gateway remove the  Souliss_SetRemoteAddress calls in the setup routine.

The code that is needed for this to work is this code in the examples:

```C
// Execute the code every 50 seconds 
if (!(phase_slow % 5)) { 
// This will enable this node to join the network dynamically, if the node already has joined then it does nothing. 
Souliss_JoinNetwork(); // Join network
```
If you have defined them in the gateway statically, then this code will do nothing. As this code is executed every 50 seconds in the example, you should be patient as the join process will take some time(up to 100 seconds).