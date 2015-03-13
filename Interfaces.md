# Introduction #

The interfaces are piece of code that allow external software to gather data from Souliss' nodes, is intended to run over Gateway or Peer nodes.
An interface that runs over a [Gateway](Gateway) node with Persistance or LastIn mode is able to provide data for the overall network, rather a Peer or a Gateway without Persistance or LastIn can serve only the data that owns.

# Setup #

Generally the available Interface are listed in the QuickConfiguration and has only an Init and a Process method

```C
/**********************************************************************/
/*!
Select the interfaces for data retrieving, those can be used  either on gateway or peer nodes.
	
Value
0x00    No selection (Default)
0x01	HTTP Command Parser
0x02	openHAB HTTP XML Interface
0x03	openHAB	UDP  XML Interface
		
*/
/**********************************************************************/
#if(QC_ENABLE && !defined(INTERFACE_INSKETCH))
#define	QC_INTERFACE   0x00
#endif
```

Once activated, you need to use the relevant methods into the sketch. See details in the wiki pages dedicated to each interface.

## Gateway Modes ##

In order to serve data from the whole network the [Gateway](Gateway) Persistance or LastIn mode shall be enabled. Refer to the wiki page dedicated to the Interface of interest to identify the supported Gateway modes.