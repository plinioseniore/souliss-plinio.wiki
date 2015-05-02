# Introduction 

An HTTP Interface is designed to allow any HTTP enabled device to send command via simple GET request, in most of the cases any application that is able to call an URL (webpage) is able to control the node via this interface.

Mostly this is used with application related to NFC tags or scheduler like Tasker. It use the same syntax of [HTTP/XML](openHAB Binding) Interface but has a lower RAM and FLASH consumption and runs on all supported boards.

## Configuration and Application Programming Interfaces (API)

To enable the HTTP Interface is enough to add ```#include "conf/HTTPInterface.h"``` within your configuration files, and use the following API

In the *setup()* init with
```C
Init_HTTPServer();
```


In the *loop()* into a *FAST* phase 
```C
Run_HTTPServer();
```

## Interaction

The following HTTP GET request are accepted:
* GET /typicals?id=_id_num_
* GET /status?id=_id_num_
* GET /force?id=_id_num_&slot=_slot_num_&val=_val_num_
* GET /force?typ=_typ_val_&val=_val_num_

The response is always an HTTP OK 200 followed by the XML:
```C
<id_n_><s_m_>_val_</s_m_><s_m+1_>_val_</s_m+1_>...<s_nodes_>_val_</s_nodes_></id_n_>
```

### Examples 

Some examples of valid URLs and response for a Gateway node with Persistance mode active and IP address 192.168.1.17

```C
Request typical logic data definition, node 0
http://192.168.1.17/typicals?id=0
<id0><s0>21</s0><s1>11</s1></id0>
```

```C
Request typical logic data definition, node 1
http://192.168.1.17/typicals?id=1
<id1><s0>11</s0><s1>11</s1><s2>11</s2><s3>11</s3></id1>
```

```C
Request actual state and then force the first logic, for node 0
http://192.168.1.17/status?id=0
<id0><s0>0</s0><s1>0</s1></id0>
http://192.168.1.17/force?id=0&slot=0&val=1
http://192.168.1.17/status?id=0
<id0><s0>1</s0><s1>0</s1></id0>
```

```C
Request actual state and then force the first logic, for node 1
http://192.168.1.17/status?id=1
<id1><s0>0</s0><s1>0</s1><s2>0</s2><s3>0</s3></id1>
http://192.168.1.17/force?id=0&slot=0&val=1
http://192.168.1.17/status?id=1
<id1><s0>0</s0><s1>0</s1><s2>0</s2><s3>0</s3></id1
```

```C
A request for a node that hasn't been connected
http://192.168.1.17/status?id=2
<id2></id2>
```