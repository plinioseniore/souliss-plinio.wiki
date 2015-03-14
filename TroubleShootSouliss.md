# Troubleshooting Souliss #

In some cases, you are not able to get in communication with nodes within your Souliss network and needs some tools to find out the problem or gives details to the support team. For this reason the layers that empower the Souliss communication has a _debug mode that logs on a console how incoming frames are processed.

## Serial Console ##

Using the serial connection between the board(s) and your PC you can retrieve the log and follow the frames that are processed by your node. By default is used the hardware USART of your microcontroller that in most of the boards is available as _Virtual COM_ to your USB connector.

You can use the _Serial Monitor_ of the Arduino IDE or other equivalent softwares. We strongly suggest the use of !PuTty that allows you to flush the content into a file.

## Enable the Debug Mode ##

Some components of Souliss has a _Debug / Logging mode_ that can be activated from the _user configuration files_ located into the _souliss/conf_ folder of your IDE. Below the list of such components:

| Component or Layer | Debug Option | Configuration File |
|---|---|---|
| vNet | VNET_DEBUG | vNetCfg.h |
| MaCaco | MaCaco_DEBUG | MaCacoCfg.h |
| uIP | UIP_LOGGING | uIPopt.h |
| Modbus | MODBUS_DEBUG | SoulissCfg.h |
| XML Interface | XMLSERVER_DEBUG | SoulissCfg.h |
| Souliss | SOULISS_DEBUG | SoulissCfg.h |

Into the sketch, add into the setup() the following code:

```C
Serial.begin(9600);
```

As important note, the debugging messages are loaded into the RAM and consume a quite big amount of, based on your configuration you can have one or more debugging mode set at same time. Using debugging mode can cause crash of the nodes due to the high RAM usage.
Is mandatory to reset the debug mode for normal operations.

Please note that microcontroller that use a _simulated virtual COM_ (like ATMega32U4 on Arduino Leonardo) can be affected in case of large use of RAM. This can prevent the microcontroller to simulate the virtual COM and this will brick your board and require to reload the boot-loader through ICSP.
Compile your sketch without downloading it to the board, check the RAM and load it only if you are not hitting the 80% threshold of used RAM.

## A sample Log ##

Once activated the debug mode, open the serial monitor to the COM port where your board is attached (if you are using a bootloader, is the same COM port used for downloading the sketch on the node) and you will see a log for each frame processed. 

Before compile you need to activate the USART at a given baudrate, if you are using the Arduino IDE just type _Serial.begin()_ in your _setup()_.

```C
(vNet)<OUT><DADDR><|0x6512><|0xB|0x17|0x6512|0x6511>
(vNet)<IN><|0x13|0x17|0x6511|0x6512|0x11|0x9|0x3|0x7B|0x8|0x0|0x0|0x11|0xFF|0x0|0x0|0x0|0x0>
(vNet)<OUT><DADDR><|0x6512><|0xB|0x17|0x6512|0x6511>
(vNet)<IN><|0x13|0x17|0x6511|0x6512|0x15|0x59|0x3|0xCB|0x8|0x0|0x0|0x0|0x0|0x0|0x0|0x0|0x0>
(vNet)<OUT><DADDR><|0x6512><|0xB|0x17|0x6512|0x6511>
(vNet)<IN><|0x13|0x17|0x6511|0x6512|0x11|0x9|0x3|0x7B|0x8|0x0|0x0|0x11|0xFF|0x0|0x0|0x0|0x0>
(vNet)<OUT><DADDR><|0x6512><|0xB|0x17|0x6512|0x6511>
(vNet)<IN><|0x13|0x17|0x6511|0x6512|0x15|0x59|0x3|0xCB|0x8|0x0|0x0|0x0|0x0|0x0|0x0|0x0|0x0> 
```