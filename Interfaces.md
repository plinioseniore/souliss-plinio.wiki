# Introduction #

The interfaces are piece of code that allow external software to gather data from Souliss' nodes, is intended to run over Gateway or Peer nodes.
An interface that runs over a [Gateway](Gateway) node with Persistance or LastIn mode is able to provide data for the overall network, rather a Peer or a Gateway without Persistance or LastIn can serve only the data that owns.

# Setup #

In order to activate an interface is enough to include the relevant configuration files

| File Name | Description |
| --- | --- |
|conf/XMLinterface.h | Control and Get data in HTTP/XML format |
|conf/ModbusTCP.h | Control and read data in Modbus TCP |
|conf/ModbusRTU.h | Control and read data in Modbus RTU |
|conf/HTTPinterface.h | Control only via HTTP |


Once activated, you need to use the relevant methods into the sketch. See details in the wiki pages dedicated to each interface.

## Gateway Modes ##

In order to serve data from the whole network the [Gateway](Gateway) Persistance or LastIn mode shall be enabled. Refer to the wiki page dedicated to the Interface of interest to identify the supported Gateway modes.