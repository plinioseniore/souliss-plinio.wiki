# Supported Hardware Platform #

Souliss is mostly written in C and can be ported easily to any microcontroller and compiler, although is released to be compiled directly with the Arduino IDE and then support AVR (ATmega) platforms. You can run Souliss over different boards with support for many transceiver and get a network in few steps.

## Supported Boards, Transceiver and I/O Boards ##

The following list board, transceiver and I/O board that are directly supported in Souliss, for those are available examples to run it in minutes:

**Boards :**
* Freaklabs Chibiduino v1
* Arduino Boards (UNO, Duemilanove, Leonardo, Ethernet, Mega)
* KMTronic DINo
* KMP Electronics DINo II
* Moteino (RFM69HW)
* Olimex AVR-!T32U4
* Olimex OLIMEXINO-32U4 
* Olimex OLIMEXINO-328
* AirQ Network ShielD v1
* AirQ Network Boards v1

**Trasceiver :**
* Atmel AT86RF230 (Wireless - 2.4 GHz IEEE 802.15.4)
* Nordic nRF24L01 and nRF24L01+ (via Hardware SPI or Software SPI)
* Wiznet W5100 (Ethernet)
* Wiznet W5200 (Ethernet)
* Wiznet W5500 (Ethernet)
* Microchip ENC28J60 (Ethernet)
* Microchip MRF24WB0MA (WiFi) up to firmware release 0x120C
* Atmel AVR USART
* Ciseco XRF 900 MHz Radio (through USART)
* Maxim RS485 (through USART)
* HopeRF RFM69HW (Wireless 800-900 MHz)

**UEXT Boards (Transcever and I/O Boards):**
* Olimex MOD-ENC28J60
* Olimex MOD-WIFI
* Olimex MOD-IO  
* Olimex MOD-IO2 
* Olimex MOD-RGB 

### Freaklabs Chibiduino ###

Runs over an Atmel ATmega328P in 8 MHz configuration and has an Atmel AT86RF230 wireless transceiver, you can use its I/O pins to link objects.
You can bridge it to Ethernet using a shield with Wiznet W5100/W5200/W5500 or a Microchip ENC28J60.

Actually only version 1 of Chibiduino is supported.

### Arduino Boards ###

Runs over Atmel ATmega328P and ATmega32U4 is 16 MHz configuration, you can add any of the supported transceiver and use its I/O pins to link objects.

Mostly the following transceiver are used: W5100 and ENC28J60 for Ethernet, nRF24L01 for wireless transmission and any RS485 through USART for bus communication.

### KMTronic DINo ###

Runs over Atmel ATmega328P and has a Microchip ENC28J60 Ethernet transceiver, it include: 
  * Four relays at 250V / 10A
  * Four opto-isolated inputs 4-24V

It can be connected directly with AC load to control them.

### KMP Electronics DINo II and ProDINo ###

Is based on previous KMTronic board but use the ATmega32U4 (as Arduino Leonardo) and the Wiznet W5200, that free RAM for user's code. Same features a previous on the I/O side.

### Olimex Boards ###

Runs over Atmel ATmega328P and ATmega32U4 is 16 MHz configuration and are directly compatible with the relevant Arduino Duemilanove and Leonardo, it can be expanded with transceiver and I/O boards using the UEXT connector.

Refer to the wiki's [Olimex Support](Olimex Support) page for further details.

### AirQ Network Boards ###

These boards communicate over a 433 MHz channel using a closed-source protocol that can be accessed using the AirQ ShielD. The AirQ boards are seen as I/O peripherals over the board, using their library you can access inputs and outputs easily.

Test was performed for boards running the sNET stack in release 1, but new ones are expected to work fine.

AirQ boards has CE marks.