# Introduction #

Souliss APIs let you program your Souliss nodes with different logics and communication paradigms in order to harvest sensor values and issue commands to actuators. The methods can be divided as follows:

* Setup/Init functions
* Read/receive functions
* Write/send functions

All logics are based on a common concept, there is an input area that is used to read the command. Whoever write on that area (a pushbutton connected to the board or to another board, an user interface, another node, ...) trigger an action, this is stored in the output area. The inputs are cleared once the action is executed.

To the user interface (like Android) only the outputs are available as feedback. *All logics are grouped by type*, 1n are lights and share (as much as possible) same commands values. For example, Typical 11 and 12 are lights, the 12 has AUTO mode to be used with a PIR sensor. The 14 is a pulsed output, to be used with electric gate (that needs only a pulse to open). 

Souliss nodes, programmatically speaking, are Arduino sketches that run a loop() function. Inside the loop, a simple interval mechanism is provided, so that you can call API functions at pre-determined intervals:

## Souliss Scheduler ##

In order to share the load on the microcontroller and avoid energy waste a simple scheduler is used in Souliss, this is build over two phases (slow and fast) that execute part of the code at regular time bases.

![](https://lh5.googleusercontent.com/-OBjTZYZdev0/Ua-4e88KZzI/AAAAAAAAAe0/okzg387w7BM/s800/Phases.png)

## Souliss APIs List ##

### Souliss_SetAddress ###

Set the vNet network configuration parameters, in case of devices with multiple interfaces shall be multiple times, is not allowed the change of the network parameters out of the setup()
```C
void Souliss_SetAddress(U16 addr, U16 subnetmask, U16 mysupernode);
```

### Souliss_SetLocalAddress ###

Define the vNet address relevant to device, this is not included in _Souliss_SetAddress_ because only one address can be declared as _Local_ also in case of boards with multiple interfaces.

If thi is missed, the board will not answer correctly to a _Database Structure Request_ from Android or any other MaCaco interface.
```C
void Souliss_SetLocalAddress(U8 *memory_map, U16 addr);
```

### Souliss_SetRemoteAddress ###

Define the vNet address of other nodes in the network that shall be monitored using this board as gateway, the address defined here will be used while building an event-based channel with other boards.

All nodes reported as remote will be available at Android or any other MaCaco interface. The _node_ parameter shall be between 1 and the maximum number of nodes allowed in your configuration setup .
```C
void Souliss_SetRemoteAddress(U8 *memory_map, U16 addr, U8 node);
```

### Souliss_GetTypicals ###
Get the list of typicals from all nodes listed as Souliss_SetRemoteAddress() or that have joined at runtime the gateway, this method shall be used on the gateway node that provide network access to the user interfaces (like [AndroidApplication SoulissApp] Android application.

The [AndroidApplication SoulissApp] has direct access to a single node, and use it as gateway to all the others (event the Ethernet ones), this simplify the portforwarding in case of remote access without a VPN.

This method needs to be into a loop() but run just once an user interface request the list of typicals. In that case, the method revert the request to all nodes and as the reply to the user interface.

```C
U8 Souliss_GetTypicals(U8 *memory_map);
```

### Souliss_CommunicationChannel ###

Open a communication channel with a node, subscribe its data and makes them available to an user interface. The communication is event-based and is not necessary poll this method quite often, just run it sometimes to check that the node is still healthy and refresh the subscription.

```C
U8 Souliss_CommunicationChannel(U16 addr, U8 *memory_map, U8
input_slot, U8 output_slot, U8 numof_slot, U8 subscr_chnl);
```

### Souliss_CommunicationChannels ###

As the previous one, but schedule the task automatically for all the remote nodes declared as Souliss_SetRemoteAddress into the gateway one.

```C
U8 Souliss_CommunicationChannels(U8 *memory_map);
```

### Souliss_JoinNetwork ###

Send a broadcast notification to declare its availability to join a Souliss network, in the network there should be a single gateway that accepts the request.

```C
void Souliss_JoinNetwork();
```

### Souliss_SetAddressingServer ###

Is used in a network without fixed addresses in the Souliss network, shall be used with a gateway and let it assign an address to peers.

```C
void Souliss_SetAddressingServer(U8 *memory_map);
```

### Souliss_SetDynamicAddressing ###

Is used in a network without fixed addresses in the Souliss network, shall be used with a node (a peer, not a gateway) and assign a temporary address to get in touch with the gateway and get a proper address.

### Souliss_SetDynamicAddressing ###

Is used in a network without fixed addresses in the Souliss network, request an address to a gateway via broadcast.

```C
void Souliss_SetDynamicAddressing();
```

void Souliss_DynamicAddressing (U8 *memory_map, const char id[], U8 size);
### Souliss_RemoteInput ###

Let a node act as a remote input for another node, it simply force a command into a peer node. It can be used to transfer a pushbutton from a node to a peer one.

```C
U8 Souliss_RemoteInput(U16 addr, U8 slot, U8 command);
```

### Souliss_RemoteInputs ###

As previous one, but transfer an array of commands and not a single one.

```C
U8 Souliss_RemoteInputs(U16 addr, U8 firstslot, U8 *commands, U8 numberof);
```

### Souliss_CommunicationData ###

This method process the incoming data, is responsible for the handling of all the communication interfaces and data parsing. It should run periodically in all nodes, the frequency shall be similar in all nodes in the network.

Having nodes that run this method too fast (compared with others in the same network) makes them able to process and send more data, this can easily saturate the slower ones.

```C
U8 Souliss_CommunicationData(U8 *memory_map, U8 *trigger);
```

### Souliss_Watchdog ###

Build a network watchdog as a virtual chain of nodes, a token is passed from each node to the next one. If one node goes off, the next in the chain didn't receive the token and goes in alarm.
Each node in the chain can go in alarm, that shall be transferred to a node able to sound the alarm out. Or all nodes shall be able to sound the alarm out.

```C
U8 Souliss_Watchdog(U8 *memory_map, U16 chain_address, U8 chain_slot, U8 alarm_command);
```


### Souliss_DigIn ###

Read a value from a digital input pin and assign the _value_ into the _slot_, is used to define the action (example Turn On Light) to a digital input.

The action is triggered on the HIGH value of the input pin, so is suggested to use a pull-down resistor in order to avoid false reading. This function, like all others input ones, act on the edge of the signal.

```C
U8 Souliss_DigIn(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_LowDigIn ###

As Souliss_DigIn but acts on LOW value and needs a pull-up value.

```C
U8 Souliss_LowDigIn(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_DigIn2State ###

Detect the steady state of an input (like a pushbutton) with two different action (_values_) for HIGH and LOW state. Wiring shall force the input to HIGH or LOW and cannot be floating or pulled-down/up.

Can be used to convert a bistable push-button into an ON/OFF command.

```C
U8 Souliss_DigIn2State(U8 pin, U8 value_state_on, U8 value_state_off, 
U8 *memory_map, U8 slot);
```

### Souliss_DigInHold ###
Detect the edge of the signal on the HIGH value or if the inputs is forced HIGH for more than some seconds (see the code for details), a single pushbutton has two different actions based on single press or long press.

The pull-down resistor must be applied and tuned properly, too high resistor values may drive a false long press.

```C
U8 Souliss_DigInHold(U8 pin, U8 value_state1, U8 value_state2, U8 *memory_map, U8 slot);
```

### Souliss_LowDigInHold ###

As Souliss_LowDigInHold but active on LOW input values.

```C
U8 Souliss_LowDigInHold(U8 pin, U8 value_state1, U8 value_state2, U8 *memory_map, U8 slot);
```

### Souliss_DigOut ###

Force to HIGH value a digital output pin if a _slot_ match a _value_, is used to assign an output pin to a logic.

```C
void Souliss_DigOut(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_nDigOut ###

Force to HIGH value a digital output pin if a _slot_ match a _value_ as bit-wise AND boolean operation, is used for a pin that needs to be activated for multiple _value_ states.

```C
void Souliss_nDigOut(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_LowDigOut ###

As Souliss_DigOut, but drives the pin LOW when activated. In normal condition the output pin is at HIGH value.

```C
void Souliss_LowDigOut(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_nLowDigOut ###

As Souliss_nDigOut, but drives the pin LOW when activated. In normal condition the output pin is at HIGH value.

```C
void Souliss_nLowDigOut(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_DigOutToggle ###

While the _slot_ match the _value_ the digital output pin will toggle once per execution cycle of the method. Can be used to flashing light or similar cases.

```C
void Souliss_DigOutToggle(U8 pin, U8 value, U8 *memory_map, U8 slot);
```

### Souliss_LinkIO ###

Move a values from an input slot to an output slot.

```C
void Souliss_LinkIO(U8 *memory_map, U8 input_slot, U8 output_slot, U8 *trigger);
```

### Souliss_LinkOI ###

Move a values from an output slot to an input slot.

```C
void Souliss_LinkOI(U8 *memory_map, U8 input_slot, U8 output_slot);
```

### Souliss_ResetOutput ###

Reset an output slot to zero.

```C
void Souliss_ResetOutput(U8 *memory_map, U8 slot);
```

### Souliss_ResetInput ###

Reset an input slot to zero.

```C
void Souliss_ResetInput(U8 *memory_map, U8 slot);
```

### Souliss_isTrigged ###

Returns true at first run, ensure that the output is forces as one shot.

```C
U8 Souliss_isTrigged(U8 *memory_map, U8 slot);
```