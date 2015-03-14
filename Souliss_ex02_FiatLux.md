# Souliss - Fiat Lux #

## Control via local and remote wall switches ##

In latin Fiat Lux means "Let There Be Light" and is the first example that include a distributed architecture,
where the wall switches are not only connected to the node that can power the lights.

In the schematic is used a Relay Board rather then an LED, using a Relay Board with an amplifier and external
power supply the circuit is quite similar to power an LED. If using an opto-insulated amplified, is just powering
an LED that will then give power to the relay coil.

The data flow is similar to Souliss_ex01_HelloWorld but with two light rather than one, more there is one addictional
node that can control the light via remote wall switches. So consider to have doubled switches in different location,
both controlling the lights.

Lights are controller by node number one and this node care of notification to Android interface.

![](https://lh5.googleusercontent.com/-cFPTQtooX0k/UYLElTMVlqI/AAAAAAAAAUI/1ng43YfUvH4/s800/soulissex02fiatlux.png)

## Control via Android Smartphone or Tablet ##

Command and feedback are then available on the Android device, with full control of your lights. The status of the lights is always available in the Android (or any other) interface, also if the command is issued from a wall switch or any other control point.

![](https://lh6.googleusercontent.com/-g5mR6Ewwzcc/UYLElG_jRTI/AAAAAAAAAUE/NpfQFMw68jI/s800/soulissex02fiatlux_1.png)

# Before Compile #

Before compile and load the code into your board, you need to perform the Quick Configuration for every board that you are planning to use.
You can refer to example Souliss_ex01_HelloWorld and QuickConfiguration for further details.

Once you have completed the Quick Configuration, you can then proceed and compile it.

# Looking into the Code # 

The code is pretty similar to previous examples, lets have a look to the differences 

### Node 1 ###

```C
       #define LIGHT1_NODE1		0			 
       #define LIGHT2_NODE1		1			 
       #define LIGHT1_NODE2		0			 
       #define LIGHT2_NODE2		1	

	// Set the typical logic to handle the lights
	Souliss_SetT11(memory_map, LIGHT1_NODE1);
	Souliss_SetT11(memory_map, LIGHT2_NODE1);
```

The T11 logic is declared two times, that is because we are planning to control two lights so we are running two instances of the logic that lets our board behave as a controller for these lights.

Each instance is assigned to an unique slot (declared with #define), each node has its own declaration that (like in this case). A slot is a part of the memory data area used to run the logics.

```C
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

		// Use Pin9 as output on the electrical load
		Souliss_DigOut(9, Souliss_T1n_Coil, memory_map, LIGHT2_NODE1);						
	} 

```

Also in the loop() the T11 is executed two times, so that the two lights will the controlled independently.

```C
	// Execute the code every time_base_slow
	if (!(phase_slow % 1))
	{                 
		// The timer handle timed-on states
		Souliss_T11_Timer(memory_map, LIGHT1_NODE1);
		Souliss_T11_Timer(memory_map, LIGHT2_NODE1);						
	} 	
```

Last difference is in the times, that were not used in the previous example. This allow to time the ON time of the lights and are part of the typical itself.

To time ON the light is enough send as command a value greater than _Souliss_T1n_Timed_ defined in _Typicals.h_

```C
       #define Souliss_T1n_Timed	0x30		// Timed ON
```

The light is then ON for _n#input_value-Souliss_T1n_Timed_ execution of _Souliss_T11_Timer_, in this case the timer is running at _phase_slow_ that by default is 10 seconds.

As example, a command of value 0x35 will time on the light for 5 cycles and so for 5 seconds.

### Node 2 ###

This node has no outputs pins but only input ones, this because that node is used to create a remote switch, remote by means of switches are not directly connected to the node (the number 1) that owns the lights.

```C
	// Set the typical to use in slot 0 and 1
	Souliss_SetT11(memory_map, LIGHT1_NODE2);
	Souliss_SetT11(memory_map, LIGHT2_NODE2);
```

Also this node has two T11, that will be used to drive the T11 on the first node, if we look at the loop()

```C
	// Execute the code every 3 time_base_fast		
	if (!(phase_fast % 3))
	{
		// Use Pin2 as ON/OFF command, if Pin2 is hold set a timer value of 15 cycle
		Souliss_DigInHold(2, Souliss_T1n_ToogleCmd, 15, memory_map, LIGHT1_NODE2);

		// Use Pin3 as ON/OFF command, if Pin3 is hold set a timer value of 15 cycle
		Souliss_DigInHold(3, Souliss_T1n_ToogleCmd, 15, memory_map, LIGHT2_NODE2);
			
		// Make Pin2 and Pin3 remote inputs for node network_address_1
		if((Souliss_Input(memory_map, LIGHT1_NODE2) !# 0x00) | (Souliss_Input(memory_map, LIGHT2_NODE2) !# 0x00))
		{
			// Send data from SLOT1
			Souliss_RemoteInput(network_address_1, LIGHT1_NODE2, Souliss_Input(memory_map, LIGHT1_NODE2));
			Souliss_ResetInput(memory_map, LIGHT1_NODE2);
				
			// Send data from SLOT2
			Souliss_RemoteInput(network_address_1, LIGHT2_NODE2, Souliss_Input(memory_map, LIGHT2_NODE2));
			Souliss_ResetInput(memory_map, LIGHT2_NODE2);
		}			
	} 
```

Instead of running _Souliss_Logic_T11_ as in the previous case, we runs _Souliss_RemoteInput_ if there is an input _Souliss_Input_. Basically an input to a local T11 logic is translated into a remote input (a command for another node) for the node that owns the lights.