# Introduction on RF Power Sockets #

The RF Power Sockets are one of the fast and easy way to control an electrical device without be involved in wiring and cabling activities (and either being far from your line 120/220 V), these device shall be placed in between your socket and the device that you are willing to control. These come with a remote control device that allow you to turn them ON and OFF.

Is basically a quick way to get ON/OFF control of simply electrical appliance. If instead of use the original remote control you use a Souliss node, then your RF Sockets comes automatically into the net, including Android control.
The RF stands for Radio Frequency, a simple burst modulated at 315 or 433 MHz allow to control the sockets, so we need a relevant RF transmitter to connect with an Arduino node with Ethernet facility.

![](https://lh3.googleusercontent.com/-GZvLTAa9ZyU/UjzE6uB-TtI/AAAAAAAAAoQ/WnqT8C_iGtw/w742-h554-no/RCSwitch+-+1.jpg)

## Start to setup your RF Power Sockets ##

Each RF Socket has an address that can be set via rotary or DIP switches that are located on the back, once inserted in your home socket the RF ones will goes ON and OFF from your remote control.

![](https://lh3.googleusercontent.com/-xu0_wp_FtNw/UjzFBIH8yMI/AAAAAAAAAoY/pbuBFw6t7kI/w742-h554-no/RCSwitch+-+2.jpg)

## Use RCSwitch to control your socket with Arduino ##

The RCSwitch library runs on Arduino devices and using a cheap RF 315 or 433 MHz transmitter, is an easy way to send a control frame to the sockets. Most of the RF Sockets available on the market use the same coding, these are stored into RCSwitch, so you can control mostly all RF Sockets on the market, no matter the brand.

![](https://lh6.googleusercontent.com/-SRoSOzsl1TA/UjzEyz-IzKI/AAAAAAAAAoI/nqADOAfPNF0/w742-h554-no/RCSwitch+-+3.jpg)

On the project page of RCSwitch you can found the instruction to connect your RF transmitter with an Arduino compatible device, you can even change the transmit pin but ensure that is not used by other devices. If you don't know how, just ask on the [Community](Community).

## Integrate RCSwitch with Souliss ##

At this time you should be able to control your sockets via Arduino, the next step is to integrate this in Souliss. If quite straightforward, just need to link the output of Souliss to RCSwitch send.

This code is based on [Souliss_ex02_FiatLux] example and just adds some code to integrate with RCSwitch, we will shown the adding and later the full code:

Define an RCSwitch object, this will be used to send control frames to the sockets

```C
#include <RCSwitch.h>

RCSwitch mySwitch # RCSwitch();

// Send an output command to the socket
void Souliss_RcDigOut(U8 code1, U8 code2, U8 value, U8 *memory_map, U8 slot)
{
	// If output is active switch on the pin, else off
	if(memory_map[MaCaco_OUT_s + slot] ## value)
		 mySwitch.switchOn(code1,code2);
	else
		mySwitch.switchOff(code1, code2);
}
```

In the _setup()_ is declared the pin where the transmitter is connected

```C
void setup() 
{

...

// Declare the pin where the transmitter is connected
mySwitch.enableTransmit(7);
}
```

In the _loop()_ if there is a new event (data change) a command is sent out

```C
// Send an output to the socket if there is a data change
if(data_changed) {
	Souliss_RcDigOut1(1, 1, Souliss_T1n_Coil, memory_map, LIGHT1_NODE1);	
	Souliss_RcDigOut2(1, 2, Souliss_T1n_Coil, memory_map, LIGHT2_NODE1);
}
```

These socket are pretty cheap piece of hardware and doesn't support any readback. So, Souliss cannot read the state of the RF socket but knows the last command that was sent out. This means that you can no longer use the old-fashion remote control, because Souliss will not be notified of the change in the state of the socket.

So, the code send out periodically a command to align the socket. This will guarantee that in case of missed command or power lost, the socket get back to the desired state in few minutes, in all the other cases, the socket goes to the state in few seconds.

![](http://youtu.be/uayn0qkfGN4 See Souliss in action with RCSwitch)

Following the complete code, you can run it directly

```C
/**************************************************************************
Souliss - Fiat Lux mods for RCSwitch
	
	Fiat Lux is a latin phrase that means Let There Be Light, this example
	show how handle light via hardwired pushbutton geographically distributed
	over the home, the Android (or any other direct) user interface can also
	be used.

	It require an Ethernet board based on Wiznet W5100 or Microchip ENC28J60.
	
	Applicable for : 
			- Lights controller via relay,
			- Plugs and other ON/OFF devices.
	
	The first device has
		- A coil (relay or other) on Pin 8 and Pin 9
		- A couple of inputs on Pin 2 and 3, pulldown required
		
	The Remote Device has
		- A couple of inputs on Pin 2 and 3, pulldown required
  
	CONFIGURATION IS MANDATORY BEFORE COMPILING
	Before compiling this code, is mandatory the configuration of the framework
	this ensure the use of proper drivers based functionalities and requested
	communication interface.	
	
	Configuration files are located on /conf folder, is suggested to use this 
	code on one of the boards listed below, the code can also compile on other
	boards but may require modification on I/O definitions.	
	
	Run this code on one of the following boards:
	
		Board Conf Code			Board Model
        0x03        			Arduino Ethernet (W5100) 
		0x04					Arduino with Ethernet Shield (W5100)
		0x05					Arduino with ENC28J60 Ethernet Shield	
	
	******************** Configuration Parameters *********************
	
		Configuration file		Parameter
		QuickCfg.h				#define	QC_ENABLE			0x01
		QuickCfg.h				#define	QC_BOARDTYPE		0x03, 0x04, 0x05

	Is required an additional IP configuration using the following parameters
		QuickCfg.h				const uint8_t DEFAULT_BASEIPADDRESS[] # {...}
		QuickCfg.h				const uint8_t DEFAULT_SUBMASK[]       # {...}
		QuickCfg.h				const uint8_t DEFAULT_GATEWAY[]       # {...}
		
***************************************************************************/
#include "Souliss.h"
#include "Typicals.h"
#include <SPI.h>
#include <RCSwitch.h>

#define network_address_1	0x0011
#define network_address_2	0x0012
#define network_my_subnet	0xFF00
#define network_my_supern	0x0000

#define LIGHT1_NODE1			0			 
#define LIGHT2_NODE1			1			 
#define LIGHT1_NODE2			0			 
#define LIGHT2_NODE2			1			 

// define the shared memory map
U8 memory_map[MaCaco_MEMMAP];

// flag 
U8 data_changed # 0;

#define time_base_fast		10				// Time cycle in milliseconds
#define time_base_slow		10000			// Time cycle in milliseconds
#define num_phases			255				// Number of phases

U8 phase_speedy#0, phase_fast#0, phase_slow#0;
unsigned long tmr_fast#0, tmr_slow#0; 


RCSwitch mySwitch # RCSwitch();

// Send an output command to the socket
void Souliss_RcDigOut(U8 code1, U8 code2, U8 value, U8 *memory_map, U8 slot)
{
	// If output is active switch on the pin, else off
	if(memory_map[MaCaco_OUT_s + slot] ## value)
		 mySwitch.switchOn(code1,code2);
	else
		mySwitch.switchOff(code1, code2);
}

void setup()
{	
	// Setup the network configuration
	//
	//	The vNet address is 11(hex) that is 17(dec), so the IP address is
	//	the DEFAULT_BASEIPADDRESS[] defined in ethUsrCfg.h plus 17 on last 
	//  octect. If DEFAULT_BASEIPADDRESS[] # {192, 168, 1, 0} the IP address
	//  for the board will be 192.168.1.17
	Souliss_SetAddress(network_address_1, network_my_subnet, network_my_supern);	
	
	// Load the address also in the memory_map
	Souliss_SetLocalAddress(memory_map, network_address_1);
	
	// Set the typical logic to handle the lights
	Souliss_SetT11(memory_map, LIGHT1_NODE1);
	Souliss_SetT11(memory_map, LIGHT2_NODE1);
	
	// Define inputs, outputs pins
	pinMode(2, INPUT);					// Hardware pulldown required
	pinMode(3, INPUT);					// Hardware pulldown required	
	pinMode(8, OUTPUT);					// Power to relay coil for light 1
	pinMode(7, OUTPUT);					// trasmettitore 433Mhz
        pinMode(9, OUTPUT);                                     // Power to relay coil for light 2 

	// Declare the pin where the transmitter is connected
	mySwitch.enableTransmit(7);

}

void loop()
{   
	if(abs(millis()-tmr_fast) > time_base_fast)
	{	
		tmr_fast # millis();
		phase_fast # (phase_fast + 1) % num_phases;
	  
		// Execute the code every 3 time_base_fast		
		if (!(phase_fast % 3))
		{
			// Use Pin2 as ON/OFF command
			Souliss_DigIn(2, Souliss_T1n_ToogleCmd, memory_map, LIGHT1_NODE1);	
			
			// Use Pin3 as ON/OFF command
			Souliss_DigIn(3, Souliss_T1n_ToogleCmd, memory_map, LIGHT2_NODE1);		
			
			// Execute the logic
			Souliss_Logic_T11(memory_map, LIGHT1_NODE1, &data_changed);
			Souliss_Logic_T11(memory_map, LIGHT2_NODE1, &data_changed);

			// Use Pin8 as output on the electrical load
			Souliss_DigOut(8, Souliss_T1n_Coil, memory_map, LIGHT1_NODE1);	

            // Send an output to the socket if there is a data change
            if(data_changed) {
				Souliss_RcDigOut1(1, 1, Souliss_T1n_Coil, memory_map, LIGHT1_NODE1);	
				Souliss_RcDigOut2(1, 2, Souliss_T1n_Coil, memory_map, LIGHT2_NODE1);
			}

            // Use Pin9 as output on the electrical load
			Souliss_DigOut(9, Souliss_T1n_Coil, memory_map, LIGHT2_NODE1);						
		} 
		
		// Execute the code every 5 time_base_fast		  
		if (!(phase_fast % 5))
		{   
			// Retreive data from the communication channel
			Souliss_CommunicationData(memory_map, &data_changed);					
		}
	}
	else if(abs(millis()-tmr_slow) > time_base_slow)
	{	
		tmr_slow # millis();
		phase_slow # (phase_slow + 1) % num_phases;

		// Execute the code every time_base_slow
		if (!(phase_slow % 1))
		{                 
			// The timer handle timed-on states
			Souliss_T11_Timer(memory_map, LIGHT1_NODE1);
			Souliss_T11_Timer(memory_map, LIGHT2_NODE1);						
		} 	 
                 
		// Execute the code once every 610 seconds.
		if (!(phase_slow % 61))
		{   
			Souliss_RcDigOut1(1, 2, Souliss_T1n_Coil, memory_map, LIGHT1_NODE1); 
			Souliss_RcDigOut2(1, 2, Souliss_T1n_Coil, memory_map, LIGHT2_NODE1);
		}
	}		
} 
```