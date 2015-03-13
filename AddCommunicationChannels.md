# Introduction

Souliss use a virtualization network layer to make communication between nodes easy and peer-to-peer, however in order to simplify the network connectivity all data shall be collected into a gateway that will make them available on SoulissApp or others user interfaces.

This architecture makes easier the routing out of your LAN, using either a VPN or a simple Port Forwarding, if you are scared about reliability you can even have more than one gateway node to switch in case of failure.

## Define a gateway node

A gateway node has no special function, just your are instructing it to gather data from other nodes in the network. Add the following code to a standard node to make it a gateway one.

```C
void Souliss_SetLocalAddress(U8 *memory_map, U16 addr);
void Souliss_SetRemoteAddress(U8 *memory_map, U16 addr, U8 node);
```

if you are using the *SpeakEasy* C Macro the above code will result in

```C
SetAsGateway(address)
SetAsPeerNode(address, index)
```

The code above declare the list of nodes (including it self) that are in your network, add this code in your setup() as shown below

```C
Souliss_SetLocalAddress(memory_map, myaddress);
Souliss_SetRemoteAddress(memory_map, node1_address, 1);	
Souliss_SetRemoteAddress(memory_map, node2_address, 2);	
...
Souliss_SetRemoteAddress(memory_map, node10_address, 10);	
```

The maximum number of remote nodes from your gateway is by default 45, it can be increased if needed but before proceed ask support in the [Community](Community )[https://groups.google.com/forum/?fromgroups#!forum/souliss forum].

Once defined the list of nodes in your network, the next step is to get data from them. There are two type of data that needs to be retrieved:
  * _Typical Code_ Are the identification code of the logics that are running into a node,
  * _Status data_ Are the live date relevant to that logics.

Let say that your node has a logic to drive an LED strip, this logic is indentified with a code (0x16) that shall be transmitter to the gateway node to let identify with kind of functionalities are available in the remote node.

The _typical code_ changes only if you change your network, adding nodes of functionality, so those information are retrieved only on request from the user interface (like SoulissApp).
```C
U8 Souliss_GetTypicals(U8 *memory_map);
```

that in case of SpeakEasy is

```C
ssGetTypicals()	
```

The _GetTypicals_ retrieve once for each device listed in the setup() as _remote node_ the information, than it stops until a new request from SoulissApp is issued. You should run this code in your loop() but it would act until trigged from the user interface.

Your code will probably look as:

```C
void loop()
{ 
  if(abs(millis()-tmr_fast) > time_base_fast)
  {	
    tmr_fast = millis();
    phase_fast = (phase_fast + 1) % num_phases;

	...	

    if (!(phase_fast % 31))
    {   
	// Get logic typicals once and at every refresh
	Souliss_GetTypicals(memory_map);
    }
	...
				
  }	
} 
```

If you try now to access your board from [AndroidApplication SoulissApp] once refreshed the database you will have a list of nodes and relevant functions (light, LED, aircon, ...). Is time to light on.

If you try at this state to power a light, you will see that your light is powered but your Android device doesn't recognize this.
To have so, you need to open a communication channel to retrieve data, this is an event-based communication, if your light goes up a notification is send, otherwise nothing (out of diagnostic polls).

A simple line of code need to be added,

```C
U8 Souliss_CommunicationChannels(U8 *memory_map);
```

that is case of SpeakEasy is

```C
ssCommunicationChannels()
```

and your code will now look like

```C
void loop()
{ 
  if(abs(millis()-tmr_fast) > time_base_fast)
  {	
    tmr_fast = millis();
    phase_fast = (phase_fast + 1) % num_phases;

	...	

    if (!(phase_fast % 31))
    {   
	// Get logic typicals once and at every refresh
	Souliss_GetTypicals(memory_map);
    }

    if (!(phase_fast % 51))
    {   
        Souliss_CommunicationChannels(memory_map);
    }
				
  }	
} 
```

There is no need to run the _CommunicationChannels_ code too fast, the event-based mechanism gives the quickest response possible, you just run this code to have some diagnostic and be advices if your nodes goes off from the network.

At this point you code is complete, as gateway you need to enable the relevant parameter in QuickConfiguration.

Starting from an hello world and using this code you can build up your network, there are many examples that refer to these API like [Souliss_ex04_WirelessMyGarage].