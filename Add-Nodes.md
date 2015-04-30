# Introduction

Souliss use a virtualization network layer to make communication between nodes easy and peer-to-peer, however in order to simplify the network connectivity all data shall be collected into a gateway that will make them available on SoulissApp or others user interfaces.

This architecture makes easier the routing out of your LAN, using either a VPN or a simple Port Forwarding, if you want increase the reliability you can even have more than one gateway node to switch in case of failure.

## Define a gateway node

A gateway node has no special function, just your are instructing it to gather data from other nodes in the network. Add the following code to a [Gateway](Gateway) node to let it collect data from all the *peer_address* defined.

```C
SetAsGateway(myaddress);
SetAsPeerNode(peer_address, index);
```

The code above declare the list of nodes (including it self) that are in your network, add this code in your setup() as shown below

```C
SetAsGateway(myaddress);
SetAsPeerNode(node1_address, 1);	
SetAsPeerNode(node2_address, 2);	
...
SetAsPeerNode(node10_address, 10);	
```

The maximum number of remote nodes from your gateway is by default 45, it can be increased if needed but before proceed ask support in the [Community](Community).

Once defined the list of nodes in your network, the next step is to get data from them. There are two type of data that needs to be retrieved:
* *Typical Codes* Are the identification codes of the logics that are running into a node,
* *Status Data* Are the live date relevant to that logics.

The ```FAST_GatewayComms();``` is used to process the communication for the gateway, this includes also the retrieve of *Typical Codes* and *Status Data*, this is defined as a general macro and doesn't need to be included into a *phase*.

Your sketch will looks like

```C
void loop()
{   
    // Here we start to play
    EXECUTEFAST() {                     
        UPDATEFAST();   

        // Run some logics here 
        FAST_510ms() {
           ....
        } 
        
        // Here we handle here the communication with Android, commands and notification
        FAST_GatewayComms();        
                        
   }
} 
```