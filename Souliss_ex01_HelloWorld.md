# Souliss - Hello World #

## Control via manual switch ##

This is the simplest examples running Souliss, it use only one node (Ethernet) connected to a !WiFi router for
remote operation from an Android device, that act on a LED. The LED can be also controller from an hardware
switch (like a standard wall switch).

![](https://lh6.googleusercontent.com/-lCcef9lh7G0/UX4rHLpHbwI/AAAAAAAAAS0/YaD9Sa2p_jc/s800/soulissex01helloworldeth1.png)

Every time that le LED state change, the Souliss framework report that to all subscribers giving them the update
value. While running the Android application, it will join the Souliss node and subscribe automatically its data,
so either a change from the wall switch or from Android itself will result into a event notification to the smartphone.

## Control via Android ##

From the smartphone or tablet you can control the LED state and get back the actual status (in case of control from the manual switch)

![](https://lh5.googleusercontent.com/-1bAi4i-VFC8/UX4rHBVG8EI/AAAAAAAAAS4/YbnoYqX3D7o/s800/soulissex01helloworldeth1_1.png)

# Looking into the Code #

The code is quite simple, but before compile is requested a simple configuration of the framework.

## Quick Configuration Mode ##

The configuration is used to include the proper code based on the hardware platform that is available, for example, Souliss can include or not a software IP stack based on the Ethernet transceiver that is used.

If you are using a device based on Wiznet W5100 (like and official Arduino Ethernet Shield) the IP stack is handled in hardware by the transceiver it self, rather other devices based on Microchip ENC28J60 require the stack in software because offer only a MAC layer.

From the user point of view there is no change in the code, you can move the same code straightforward from board based on W5100 to ENC28J60 and viceversa. So is needed specify the used board before start the compiling.

The Quick Configuration mode give that opportunity in a simple way, edit (is suggested Notepad++) conf/QuickCfg.h according to the information included into the example:

```C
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
		0x04			        Arduino with Ethernet Shield (W5100)
		0x05				Arduino with ENC28J60 Ethernet Shield	
	
	******************** Configuration Parameters *********************
	
		Configuration file		Parameter
		QuickCfg.h			#define	QC_ENABLE			0x01
		QuickCfg.h			#define	QC_BOARDTYPE		0x03, 0x04, 0x05

	Is required an additional IP configuration using the following parameters
		QuickCfg.h			const uint8_t DEFAULT_BASEIPADDRESS[] # {...}
		QuickCfg.h			const uint8_t DEFAULT_SUBMASK[]       # {...}
		QuickCfg.h			const uint8_t DEFAULT_GATEWAY[]       # {...}
```


As you can see there are three type of boards that runs this code: Arduino Ethernet (W5100), Arduino with Ethernet Shield (W5100) and Arduino with ENC28J60 Ethernet Shield for each of them there is an hex value that shall be included in the QuickCfg.h file in the define for QC_BOARDTYPE.

In this way we are declaring the hardware platform that we are using in that moment, note that you always need to select the board type on the IDE.

One more step is the configuration of the IP details, these are general and shall not be changed while loading different type of boards (like a non Ethernet one), are required if you would interact with the Android interface or with others Ethernet boards.

Details on the IP configuration are available [here](QuickConfiguration)

## Details on the APIs ##

In the example there is a lot of code that is recurrent in all the examples, the most important are the followings:

```C
// network addresses
#define network_address_1	0x0011 			// 0x0011 is equal to 17 in decimal
#define network_my_subnet	0xFF00
#define network_my_supern	0x0000
```

The code above define the vNet address (that for an Ethernet node is related to the IP address) and the subnetmask.

In the setup()

```C
	// Setup the network configuration
	//
	//	The vNet address is 11(hex) that is 17(dec), so the IP address is
	//	the DEFAULT_BASEIPADDRESS[] defined in ethUsrCfg.h plus 17 on last 
	//  octect. If DEFAULT_BASEIPADDRESS[] # {192, 168, 1, 0} the IP address
	//  for the board will be 192.168.1.17
	Souliss_SetAddress(network_address_1, network_my_subnet, network_my_supern);		

	// Load the address also in the memory_map
	Souliss_SetLocalAddress(memory_map, network_address_1);	
	
	// Set the typical logic to use, T11 is a ON/OFF Digital Output with Timer Option
	Souliss_SetT11(memory_map, LEDLOGICNO);
	
	// Define inputs, outputs pins
	pinMode(2, INPUT);					// Hardware pulldown required
	pinMode(9, OUTPUT);					// Power the LED
```

The vNet address is set and is declated as LocalAddress, the LocalAddress inform the framework on how many nodes are expected in the network. In this case we have just one node, so looks no so meaningful, but next example will clarify that.

The _typical_ logic is a pre-defined set of code that is used to interact with the object connected to the board, in this case we have one pushbutton and one LED. Using Souliss_SetT11(memory_map, LEDLOGICNO) is declared a T11 object (ON/OFF Digital Output with Timer Option) that is attached to LEDLOGICNO slot.

Have a look to the [Data Structure](Data Structure) for a better understanding of slots.

If we would like to add more devices, we just need to declare more of them. For example we can add Souliss_SetT11(memory_map, _slotnumber_) to control one more LED.

Then there are the pinMode to attach the pushbutton and the LED, of cource if we need to define more of these, additional pinMode are required.

In the loop() :

```C
		// Execute the code every 3 time_base_fast		
		if (!(phase_fast % 3))
		{
			// Use Pin2 as ON command, Pin3 as OFF command
			Souliss_DigIn(2, Souliss_T1n_ToogleCmd, memory_map, LEDLOGICNO);		
			
			// Execute the logic that handle the LED
			Souliss_Logic_T11(memory_map, LEDLOGICNO, &data_changed);

			// Use Pin9 as output to power the LED
			Souliss_DigOut(9, Souliss_T1n_Coil, memory_map, LEDLOGICNO);	
		} 
```


Every three times we excetute a read of the input with Souliss_DigIn(2, Souliss_T1n_ToogleCmd, memory_map, LEDLOGICNO), then we execute the logic Souliss_Logic_T11(memory_map, LEDLOGICNO, &data_changed) and write the result in to the output pin Souliss_DigOut(9, Souliss_T1n_Coil, memory_map, LEDLOGICNO).

The logic itself define if the LED shall be turned ON/OFF or timed, based on the inputs. The Android application or any other gateway interface can write directly into the logic, so in this stage you don't see any input from Android in the code, but you can use the application to control the LED.

```C
		// Execute the code every 5 time_base_fast		  
		if (!(phase_fast % 5))
		{   
			// Retreive data from the communication channel
			Souliss_CommunicationData(memory_map, &data_changed);
		}
```

Then every five times we process the communication data, so every data that is coming on the media (Ethernet in this case), so is here that come in the Android or any other gateway (not used in this example). From the user point of view there is no action, the framework handle automatically inputs from the Ethernet interface and process those data accordingly.

There is no code for timer, so in this case, you cannot time the ON state of the LED (it is available in next examples).

## Compile and play ##

If you have configured properly the framework you are now able to compile and load Souliss, control the LED from Android or a pushbutton, this is your Hello World.