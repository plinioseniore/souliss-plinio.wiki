# Introduction

Souliss doesn't use the standard Arduino Ethernet Library for several reasons, but for compatibility is offered the opportunity to run the methods from the Arduino Ethernet Library also in the Souliss based sketchs.

This works only for the Ethernet controller Wiznet W5100 and W5200, but isn't supported for Microchip ENC28J60 and MRF24WB0MA.


## Compatibilty Mode

The compatiblity mode shall be activates in QuickConfiguration using the option _Gateway with Arduino Library Compatibility_ in *QC_GATEWAYTYPE* and reserve the socket number 0 and 1 for Souliss/vNet.

Is expected that all library based on Arduino Ethernet Library can work directly without or with minor modification. The Ethernet.begin methods doesn't require the MAC address, as is set into the _ethUsrCfg.h_ configuration file.

The use of DNS and DHCP needs a large amount of RAM and FLASH space.

## Use Arduino Ethernet Library in Souliss

Ensure that *QC_GATEWAYTYPE* is set at _Gateway with Arduino Library Compatibility (0x05)_

### Set a fixed IP address

Insert after the #includes
```C
IPAddress ip(192, 168, 1, 77);
IPAddress gateway(192, 168, 1, 1);
IPAddress subnet(255, 255, 0, 0);
```

Insert in the setup()
```C
Ethernet.begin(ip, gateway, subnet);
SetAsGateway(ip[3]);
```

### Use a Dynamic IP address using DHCP

Insert after the #includes
```C
IPAddress ip(192, 168, 1, 77);
IPAddress gateway(192, 168, 1, 1);
IPAddress subnet(255, 255, 0, 0);
```

Insert in the setup()
```C
// Try to reach a DHCP server for an IP address
if(Ethernet.begin()##0)
	Ethernet.begin(ip, gateway, subnet);		
else
	ip # Ethernet.localIP();					
	
	SetAsGateway(ip[3]);						
												
```

Once used one of those setup you can use all other methods based on Arduino Ethernet Library as per standard sketches, if you are using a library that embed the IP configuration, ensure to remove the MAC address from the calls of Ethernet.begin().