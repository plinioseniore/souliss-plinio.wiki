# Souliss - Hello World with Olimex #

## Control your LEDs

This is the simplest examples running Souliss over an Olimexino-328, it use one MOD-WIFI module (or MOD-ENC28J60) to connected to a WiFi router for remote operation from an Android device, that act on a LED.
The LED can be also controller from an hardware switch (like a standard wall switch).

Every time that le LED state change, the Souliss framework report that to all subscribers giving them the update value. While running the Android application, it will join the Souliss node and subscribe automatically its data, so either a change from an external cause (like a wall switch) or from Android itself will result into a event notification to the smartphone.

Into the example ssOlimex_ex01_LEDs there are the details for the connection and the configuration settings that must be used before compiling and loading the code.

![](https://lh4.googleusercontent.com/-wZBnNa0EaWo/UYLFiXSsvPI/AAAAAAAAAUo/ycTrPL289BY/s800/ssolimexex01leds.png)

Basically there is nothing different from [Souliss_ex01_HelloWorld](Souliss_ex01_HelloWorld), is only required to specify the hardware setup used.

```C
	Board Conf Code			Board Model
	0x09				Olimex OLIMEXINO-328 	with MOD-ENC28J60 (UEXT)
	0x0C				Olimex OLIMEXINO-328 	with MOD-WIFI	  (UEXT) 	
```

All the other configuration from the vNet and IP address are same as using Souliss with other boards, of course if you are using MOD-WIFI is then requested to specify in QuickCfg.h the accounts of your local WiFi network.

```C
// Connection mode
#	define	WiFi_Infrastracture		1
#	define	WiFi_AdHoc			0

// Network protection type
#	define	WiFi_OpenNetwork		0	
#	define	WiFi_WEP 	                0
#	define	WiFi_WPA			0
#	define	WiFi_WPA2			1

// Network name and password
#	define	WiFi_SSID			"mywifi"
#	define	WiFi_Password			"mypassword"
```

Note that the WiFi authentication will lock the board in case of failure, so if your board is not connected nothing will work, ever the ping. You can easily verify the devices connected in your WiFi network from the administration panel of your router, looking for the MAC address.

The use of MOD-WIFI and Microchip MRF24WB0MA doesn't allow the use of user-defined MAC address, so what specified in 
```C
const uint8_t MAC_ADDRESS[] # {0x1A, 0xA6, 0x49, 0x6B, 0x00, 0x01};
``` 
will not have effect, the MAC address of the MRF24WB0MA is printed on the front label.

Please note that the firmware of MRF24WB0MA  may affect compatiblity with Souliss drivers for this module, refer to [Supported Hardware](Supported Hardware Platform)