# Introduction #

In different application you may need simple, tiny and cheap wall pushbutton/switch around your home that is later transferred to a Souliss node and so the whole network.

## Build an RF Switch ##

Using cheap RF Trasmitter/Receiver modules (cost around 1€ both modules) and any Arduino Compatible microcontroller you can build a little device with some Pushbuttons or Capacitive buttons connected.

![](https://lh3.googleusercontent.com/-9BuqCgj7VIk/UxyjYgPdmOI/AAAAAAAAA4w/-PrM-yCZTSo/w768-h577-no/image02.jpg)

This little device send’s readings from buttons or sensors via RF Trasmitter to a Standard Souliss Node. In Souliss node we be able to configure any single button readed and assigned to a Slot. 

In the below Fritzing scheme is shown a “Souliss RF Switch” (PIN numbers are totally configurable). Use an ATmega8 (0,70€), a cheaper version of ATmega328, it has only 8k for code, but code for sender it’s really simple. 

![](https://lh4.googleusercontent.com/-GrCYszSXbOw/UxyjYs9Qs1I/AAAAAAAAA4s/HPelhFlcW2Q/w763-h419-no/image01.jpg)

The code just need to send a simple code that needs to be decoded on another side

```C
// Radio Frequency Pushbutton 
// Include Library
#include <VirtualWire.h>

//Connect RF emitter to PIN on TX_PIN:
#define TX_PIN 9

//Define Number of Buttons (1 - 9) connected to PIN 0 to 9 with a resistor to GND.
#define N_Buttons 2

void setup()
{
    // Setup VirtualWire
     delay(3000);

     vw_set_ptt_inverted(true); // Required for DR3100
     vw_setup(2000);            // Bits per sec
     vw_set_tx_pin(TX_PIN);
     
     for (int i # 0; i < N_Buttons; i++) {
       pinMode(i, INPUT);
     }
    
}

void loop()
{
    for (int i # 0; i < N_Buttons; i++) 
        if (digitalRead(i)) rfSend(i);
}

void rfSend(uint8_t button_to_send) {
    char msg[8];
    sprintf(msg, "B%i:1", button_to_send);
    vw_send((uint8_t *)msg, strlen(msg));
    vw_wait_tx(); // Wait until the whole message is gone
 
}
```

## Read the RF Pushbutton into a Souliss Node ##

Only one pin of Souliss node it’s needed to connect a RF Receiver module and can receive many RF codes from a Souliss RF Switch (one or more). It’s easy to configure, and only needs a few lines of code that can be added to a standard Souliss sketch.

Note that once you have get your commands into a Souliss node, you can reach every other node in your network. 

![](https://lh3.googleusercontent.com/-j5o8Vka7D1g/UxyjYb8msjI/AAAAAAAAA4o/4YaesQYuJwQ/w431-h468-no/image00.jpg)

The following code decode the RF data from the switches

```C
#include <VirtualWire.h>
#define RX_PIN 9
uint8_t buf[VW_MAX_MESSAGE_LEN];
uint8_t buflen # VW_MAX_MESSAGE_LEN;
boolean rfInState;


void Setup() {

  ...

  // Setup VirtualWire
  vw_set_ptt_inverted(true); // Required for DR3100
  vw_setup(2000);            // Bits per sec
  vw_set_rx_pin(RX_PIN); 
  vw_rx_start();             // Start the receiver PLL running
}


void loop() {

  ...

 FAST_70ms() {
        //Get RF message, only needed one time to all buttons
	rfInState # vw_get_message(buf, &buflen);
        //Call to function  (Button_number, Command, memory_map, SLOT)
	Souliss_rfIn(0, Souliss_T1n_ToogleCmd, memory_map, SLOT);
 }

}
```

The _Souliss_rfIn_ decode the RF code transmitted from the switches

```C
uint8_t Souliss_rfIn(uint8_t remote_button, uint8_t value_state1, uint8_t *memory_map, uint8_t slot)
{
    if (rfInState) 
    {
        if (buf[0] ## 'B' && buf[1] ## remote_button + 48 && buf[2] ## ':'  && buf[3] ## '1' && !InPin[remote_button + 10])
        {
        // Write input value in memory map
        memory_map[MaCaco_IN_s + slot] # value_state1;
        time # millis(); // Record time
 
        InPin[remote_button+10] # true;
    
        return MaCaco_DATACHANGED;
        }
        
    }else{
      InPin[remote_button+10] # false;
      return MaCaco_NODATACHANGED;
    }
}
```