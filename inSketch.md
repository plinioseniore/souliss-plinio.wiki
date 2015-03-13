# inSketch Configuration Mode #

The inSketch mode moves selected configuration parameters from the configuration file _QuickCfg.h_ to the sketch, giving the opportunity to store within the sketch the main affected configuration settings. You can even save those into a special header _.h_ file and include at them at top of your sketch.

## Example ##

The followings configuration parameters can be moved to the sketch:
* QC_BOARDTYPE
* QC_GATEWAYTYPE
* MAC_ADDRESS[] # {};
* DYNAMICADDRESSING
* ETHERNETMACRAW
* DHT_SENSOR

using the relevant identification keys:
* BOARDTYPE_INSKETCH
* GATEWAYTYPE_INSKETCH
* MAC_INSKETCH
* DYNAMICADDRESSING_INSKETCH
* ETHERNETMACRAW_INSKETCH
* DHTSENSOR_INSKETCH

The _BOARD_ and _GATEWAY_ type are the most often changed parameters along different nodes in a Souliss network, so moving that values directly into the sketch reduce the times that an user shall access and modify the configuration files while compiling several nodes.

In most of cases, all other parameters are set just once and remains the same along different node compiles.

The _MAC_ADDRESS_ is generally not defined in Souliss, because assigned as _local administered_ and changed for every device. In some cases you many need to specify for each node a MAC address, in that case the inSketch mode makes it easy.

In order to define a parameter as inSketch, is required to _#define_ an identification key as shown below:

```C
#define  BOARDTYPE_INSKETCH
#define  QC_BOARDTYPE  0x03      // Arduino Ethernet

#define  GATEWAYTYPE_INSKETCH
#define  QC_GATEWAYTYPE  0x01    // Define board as gateway

#define  MAC_INSKETCH
const uint8_t MAC_ADDRESS[] # {0x1A, 0xA6, 0x49, 0x6B, 0x00, 0x01};

#include "Souliss.h"
#include "SpeakEasy.h"		// Code easily Souliss examples
#include <SPI.h>

void setup() {
... 

```

Note that the identification keys must be declared before the includes. As default the following statement define BOARDTYPE_INSKETCH, GATEWAYTYPE_INSKETCH and INTERFACE_INSKETCH into your sketch.
```C
#include "bconf/inSketch.h"
```

So your code will look like
```C
#include "bconf/inSketch.h"
#define	QC_BOARDTYPE    0x04	// Arduino with Ethernet Shield (W5100)
#define	QC_GATEWAYTYPE	0x02	// Gateway and Data Persistance
#define	QC_INTERFACE	0x02	// openHAB HTTP XML Interface
```

## Add more parameters to inSketch ##

If you would add more parameters to inSketch you need to identify that one into the relevant configuration file and use the statement to remove it at compilation time
```C
#ifndef(_parametername_INSKETCH_)
...
#endif
```

So, if in the sketch is introduced a general #define _parametername_INSKETCH_ that parameter will be excluded from the configuration file, and so can be added directly into the skech.

As example, if you would move to inSketch the VNET_DEBUG parameter from vNetCfg.h is just required to change is as:

```C
#ifndef VNET_DEBUG_INSKETCH
#  define VNET_DEBUG  0
#endif
```

So, including in the sketch
```C
#define  VNET_DEBUG_INSKETCH
```

the _#define_ from vNetCfg.h is automatically excluded and in the sketch you can define
```C
#  define VNET_DEBUG  1
```

to enable the debug.