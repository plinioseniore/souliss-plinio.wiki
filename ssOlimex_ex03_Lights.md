# Souliss - Lights control with Olimex relay board 

## Android and Modbus Control 

This node can control the relays of the Olimex MOD-IO via Android or any Modbus master application, is connected to the internal network (LAN) via Olimex MOD-ENC28J60 trasceiver based on Microchip ENC28J60. The logics to control the relays runs on the Atmel ATmega32U4 installed on the Olimexino-32U4 board.

Wiring two standard wall switches to the GPIOs of the MOD-IO2 the relays can be controlled directly also in case of missing connection to the network. The MOD-IO has opto-isolated inputs, if isn't necessary an isolation use an external pullup or pulldown connected to the board supply, this will enable the use of standard wall switches. 

![](https://lh4.googleusercontent.com/-leKAQlP_QOU/UYLFlPFlIvI/AAAAAAAAAU4/Ovoz6C0vuvs/s800/ssolimexex03lights.png)

This example is same as [ssOlimex_ex02_Lights](ssOlimex_ex02_Lights) but just use a different relay board, refer to that example also for Modbus control.