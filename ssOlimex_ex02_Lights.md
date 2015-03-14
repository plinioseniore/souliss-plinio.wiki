# Souliss - Lights control with Olimex relay board # 

## Android and Modbus Control ##

This node can control the relays of the Olimex MOD-IO2 via Android or any Modbus master application, is connected to the internal network (LAN) via Olimex MOD-ENC28J60 trasceiver based on Microchip ENC28J60. 

The logics to control the relays runs on the Atmel ATmega32U4 installed on the Olimexino-32U4 board. Wiring two standard wall switches to the GPIOs of the MOD-IO2 the relays can be controlled directly also in case of missing connection to the network.

![](https://lh4.googleusercontent.com/-hq4APCdhNbk/UYLFjjQHBmI/AAAAAAAAAUw/ZoUn9S8F1Ak/s800/ssolimexex02lights.png)

To connect the Olimex's boards refer to [OlimexSupport] not all the wires of the UEXT shall be extended, in this case to the ENC28J60 are required only the SPI, rather the relay board needs only the I2C. Extending the I2C to the transceiver will result in lost of functionality because the pins dedicated to UEXT I2C are used in the transceiver as interrupts.

## Access you relays via Modbus ##

In the description of the example are listed the Modbus registers used

```C
Modbus Map (Register, Functional Code)
	- Light 1 ON/OFF  Request at (R 0x00 - 0001, FC 0x01, 0x05) or (R 0x00 - 0001, FC 0x02)	
	- Light 2 ON/OFF  Request at (R 0x08 - 0009, FC 0x01, 0x05) or (R 0x08 - 0009, FC 0x02)	
		
	- Light 1 State at (R 0x2000 - 8193, FC 0x01) or (R 0x2000 - 8193, FC 0x02)
	- Light 2 State at (R 0x2008 - 8201, FC 0x01) or (R 0x2008 - 8201, FC 0x02)
```

As important note, in the code isn't specified witch are the registers, those are automatically assigned based on the slot where the relevant logic is assigned.

In this case the request to turn the light ON or OFF is at register 0x00 for first one and 0x08 for the other, these are available as Coils (functional codes 0x01 and 0x05) or Discrete Inputs (functional code 0x02). The actual state of the lights is at 0x2000 and 0x2008 and can only be read, so only functional codes 0x01 and 0x02 can be used.