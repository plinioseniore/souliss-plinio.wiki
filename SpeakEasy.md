# Speak Easy Code Style #

Looking to Souliss code you will found that most of the code is repeated through sketches and is used to make a general setup of the coding environment, so in order to make the code more readable *Speak Easy* is introduced.

## Use Speak Easy Macros ##

Behind **Speak Easy** there is a set of [macro](http://en.wikipedia.org/wiki/C_preprocessor#Macro_definition_and_expansion) that are processed before the sketch get compiled. Basically using *Speak Easy* most of code is not written by the user, but from the C preprocessor. Note that this doesn't effect performance and resource usage.

The scope of this wiki isn't to list all *Speak Easy* API, because the file _Speak Easy.h_ is itself a list of macro against API. Below is shown an example of a simple code written using this style:

```C
#include "Souliss.h"
#include "Speak Easy.h"					// Is a library to code easy Souliss examples
#include <SPI.h>

// Define the network configuration
//
// In the QuickCfg.h file set DEFAULT_BASEIPADDRESS[] = {192,168,1,0}
#define myvNet_address		0x0011 			// 0x0011 is equal to 17 in decimal
#define myvNet_subnet		0xFF00
#define myvNet_supern		0x0000
// defining myvNet_address as 0x0011 (is hexadecimal, in decimal is uqual to 17) gives
// as IP address 192.168.1.17, use this address in SoulissApp 

#define MYLEDLOGIC			0		// This identify the number of the LED logic

void setup()
{	
	// Setup the network configuration
	//
	// The vNet address is 11(hex) that is 17(dec), so the IP address is
	// the DEFAULT_BASEIPADDRESS[] defined in ethUsrCfg.h plus 17 on last 
	// octect. If DEFAULT_BASEIPADDRESS[] = {192, 168, 1, 0} the IP address
	// for the board will be 192.168.1.17
	Souliss_SetAddress(myvNet_address, myvNet_subnet, myvNet_supern);		
	
	SetAsGateway(myvNet_address);		// Set this node as gateway for SoulissApp	
	Set_SimpleLight(MYLEDLOGIC);		// Define a simple LED light logic
	
	// We connect a pushbutton between 5V and pin2 with a pulldown resistor 
	// between pin2 and GND, the LED is connected to pin9 with a resistor to
	// limit the current amount
	pinMode(2, INPUT);					// Hardware pulldown required
	pinMode(9, OUTPUT);					// Power the LED
}

void loop()
{ 
	// Here we start to play
	EXECUTEFAST() {						
		UPDATEFAST();	
		
		FAST_50ms() {	// We process the logic and relevant input and output every 50 milliseconds
			ssDigIn(2, Souliss_T1n_ToogleCmd, MYLEDLOGIC);			// Use the pin2 as ON/OFF toogle command
			Logic_SimpleLight(MYLEDLOGIC);							                        // Drive the LED as per command
			ssDigOut(9, Souliss_T1n_Coil, MYLEDLOGIC);			// Use the pin9 to give power to the LED according to the logic
		} 
			  
		FAST_70ms() {   // We check incoming communication data every 70 milliseconds
			// Here we handle here the communication with Android, commands and notification
			// are automatically assigned to MYLEDLOGIC
			ProcessCommunication();										
		}			
	}
} 
```

## Comparison with and without SpeakEasy ##

Using SpeakEasy makes the sketch short and easy to be read, the following comparison makes easier to identify how code is affected while using SpeakEasy.

All Souliss sketches use a simple scheduler to execute multiple task at specified rates, that result in:

```C
// define the shared memory map
U8 memory_map[MaCaco_MEMMAP];

// flag 
U8 data_changed = 0;

#define time_base_fast		10	// Time cycle in milliseconds
#define time_base_slow		10000	// Time cycle in milliseconds
#define num_phases		255	// Number of phases

U8 phase_speedy=0, phase_fast=0, phase_slow=0;
unsigned long tmr_fast=0, tmr_slow=0;  

void setup()
{
...
}

void loop()
{ 
	// The Souliss methods are scheduled in phases, this allow load
	// balance and proper timing.

	if(abs(millis()-tmr_fast) > time_base_fast)
	{	
		tmr_fast = millis();
		phase_fast = (phase_fast + 1) % num_phases;

		// Execute the code every 5 time_base_fast (50 ms)		
		if (!(phase_fast % 5))
		{
                  ...
                }
         }
```

This code is repeated over all sketches and can be reduced drastically as follow

```C
#include "SpeakEasy.h"

void setup()
{
...
}

void loop()
{ 
	// Here we start to play
	EXECUTEFAST() {						
		UPDATEFAST();	
		
		FAST_50ms() {	// Execute every 50 milliseconds
                    ....
                }
```

You can simply open SpeakEasy.h file in order to find all the way to short your sketch.