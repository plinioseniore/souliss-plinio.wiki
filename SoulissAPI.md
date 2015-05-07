# Introduction

Souliss APIs let you program your Souliss nodes with different logics and communication paradigms in order to harvest sensor values and issue commands to actuators. The methods can be divided as follows:

* Setup/Init functions
* Read/receive functions
* Write/send functions

All logics are based on a common concept, there is an input area that is used to read the command. Whoever write on that area (a pushbutton connected to the board or to another board, an user interface, another node, ...) trigger an action, this is stored in the output area. The inputs are cleared once the action is executed.

To the user interface (like Android) only the outputs are available as feedback. *All logics are grouped by type*, 1n are lights and share (as much as possible) same commands values. For example, Typical 11 and 12 are lights, the 12 has AUTO mode to be used with a PIR sensor. The 14 is a pulsed output, to be used with electric gate (that needs only a pulse to open). 

Souliss nodes, programmatically speaking, are Arduino sketches that run a loop() function. Inside the loop, a simple interval mechanism is provided, so that you can call API functions at pre-determined intervals:

## Souliss Scheduler ##

In order to share the load on the microcontroller and avoid energy waste a simple scheduler is used in Souliss, this is build over two phases (slow and fast) that execute part of the code at regular time bases.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/scheduler/%5BNEW%5D%20Souliss%20Scheduler.png)

All the code included in the schedule at 50 ms will be executed at this rate, without preemption.

```C
FAST_50ms() {
  ...
}
```

## Souliss APIs List 

The Application Programming Interface are the methods used into an user sketch, those are grouped based on their scope and are defined as C Macro in the [SpeakEasy](https://github.com/souliss/souliss/blob/friariello/base/SpeakEasy.h):

* Network Setup
* Communication
* Publish/Subscribe
* Local I/O

## Network Setup

### SetAddress
Set the vNet network configuration parameters, in case of devices with multiple interfaces shall be multiple times, is not allowed the change of the network parameters out of the setup()
```C
SetAddress(U16 addr, U16 subnetmask, U16 mysupernode);
```


### SetAsGateway
Define the vNet address relevant to device, this is not included in _Souliss_SetAddress_ because only one address can be declared as _Local_ also in case of boards with multiple interfaces.

If thi is missed, the board will not answer correctly to a _Database Structure Request_ from Android or any other MaCaco interface.
```C
SetAsGateway(U16 address);
```

### SetAsPeerNode
Define the vNet address of other nodes in the network that shall be monitored using this board as gateway, the address defined here will be used while building an event-based channel with other boards.

All nodes reported as remote will be available at Android or any other MaCaco interface. The _node_ parameter shall be between 1 and the maximum number of nodes allowed in your configuration setup .
```C
SetAsPeerNode(U16 address, U8 index);
```

### SetIPAddress
Define an IP address and relevant subnetmask and IP gateway, this set automatically also the vNet address of the node using the last byte of the IP address.

```C
SetIPAddress(U8* ip_address, U8* subnet_mask, U8* ip_gateway);
```

### SetAddressingServer
Is used in a network without fixed addresses in the Souliss network, shall be used with a [Gateway](Gateway) and let it assign an address to peers. It doesn't set the IP address of the [Gateway](Gateway) node, that must be set before the use of this method.

```C
SetAddressingServer();
```

### SetDynamicAddressing
Is used in a network without fixed addresses in the Souliss network, shall be used with Peer nodes to assign a temporary address while getting from the [Gateway](Gateway) a final address to be stored in the EEPROM.

```C
SetDynamicAddressing();
```

### GetAddress
It follows the ```SetDynamicAddressing();``` and start the process to get an address from the [Gateway](Gateway).


```C
GetAddress();
```

### FAST_GatewayComms
Process all the communication relevant for a [Gateway](Gateway), this include also the process of communication channels defined with ```SetAsPeerNode``` and the retrieve of [Typicals](Typicals) for the [user interfaces](User Interfaces).

Is a composite macro and doesn't need to be placed inside a *PHASE*.

```C
FAST_GatewayComms();
```

### FAST_BridgeComms
Process the communication and data routing/bridging in case of nodes with multiple communication interface.

Is a composite macro and doesn't need to be placed inside a *PHASE*.

```C
FAST_BridgeComms();
```

### FAST_PeerComms
Process the communication for a standard Peer node.

Is a composite macro and doesn't need to be placed inside a *PHASE*.

```C
FAST_PeerComms();
```

### START_PeerJoin
Broadcast periodically the node addressing details till it get a subscription from a [Gateway](Gateway). Is also used to build dynamically the communication path between nodes.

Is a composite macro and doesn't need to be placed inside a *PHASE*.

```C
START_PeerJoin()
```

### SLOW_PeerJoin
Broadcast periodically the node addressing details and is unrelated with the subscription state, useful to rebuild the subscription and communication paths in case of reboot of nodes.

Is a composite macro and doesn't need to be placed inside a *PHASE*, shall be located into the *SLOW* group.

```C
SLOW_PeerJoin()
```

## Communication

### RemoteInput 

Let a node act as a remote input for another node, it simply force a command into a peer node. It can be used to transfer a pushbutton from a node to a peer one.

```C
RemoteInput(U16 addr, U8 slot, U8 command);
```

### Souliss_RemoteInputs

As previous one, but transfer an array of commands and not a single one.

```C
RemoteInputs(U16 addr, U8 firstslot, U8 *commands, U8 numberof);
```

### Souliss_Watchdog 

Build a network watchdog as a virtual chain of nodes, a token is passed from each node to the next one. If one node goes off, the next in the chain didn't receive the token and goes in alarm.
Each node in the chain can go in alarm, that shall be transferred to a node able to sound the alarm out. Or all nodes shall be able to sound the alarm out.

```C
Watchdog(U16 chain_address, U8 chain_slot, U8 alarm_command);
```

## Publish/Subscribe

Using this methods gives a communication path that is free from the *SLOT* and *TYPICAL* relation, more details in [peer to peer communication](Peer2Peer).

### Publish

Broadcast (a multicast option is available) a topic to other nodes, optionally data can be send together with a specific topic.

```C
publish(topic);
```

### Subscribe

Is a trigger for any user code relevant to specific topic

```C
subscribe(topic);
```

## Local I/O

### DigIn 

Read a value from a digital input pin and assign the _value_ into the _slot_, is used to define the action (example Turn On Light) to a digital input.

The action is triggered on the HIGH value of the input pin, so is suggested to use a pull-down resistor in order to avoid false reading. This function, like all others input ones, act on the edge of the signal.

```C
U8 DigIn(U8 pin, U8 value, U8 slot);
```

### LowDigIn

As DigIn but acts on LOW value and needs a pull-up value.

```C
U8 LowDigIn(U8 pin, U8 value, U8 slot);
```

### DigIn2State 

Detect the steady state of an input (like a pushbutton) with two different action (_values_) for HIGH and LOW state. Wiring shall force the input to HIGH or LOW and cannot be floating or pulled-down/up.

Can be used to convert a bistable push-button into an ON/OFF command.

```C
U8 DigIn2State(U8 pin, U8 value_state_on, U8 value_state_off, U8 slot);
```

### DigInHold 

Detect the edge of the signal on the HIGH value or if the inputs is forced HIGH for more than some seconds (see the code for details), a single pushbutton has two different actions based on single press or long press.

The pull-down resistor must be applied and tuned properly, too high resistor values may drive a false long press.

```C
U8 DigInHold(U8 pin, U8 value_state1, U8 value_state2, U8 slot);
```

### LowDigInHold 

As LowDigInHold but active on LOW input values.

```C
U8 LowDigInHold(U8 pin, U8 value_state1, U8 value_state2, U8 slot);
```

### DigOut 

Force to HIGH value a digital output pin if a _slot_ match a _value_, is used to assign an output pin to a logic.

```C
DigOut(U8 pin, U8 value, U8 slot);
```

### nDigOut 

Force to HIGH value a digital output pin if a _slot_ match a _value_ as bit-wise AND boolean operation, is used for a pin that needs to be activated for multiple _value_ states.

```C
nDigOut(U8 pin, U8 value, U8 slot);
```

### LowDigOut 

As DigOut, but drives the pin LOW when activated. In normal condition the output pin is at HIGH value.

```C
LowDigOut(U8 pin, U8 value, UU8 slot);
```

### nLowDigOut 

As nDigOut, but drives the pin LOW when activated. In normal condition the output pin is at HIGH value.

```C
nLowDigOut(U8 pin, U8 value, U8 slot);
```

### DigOutToggle 

While the _slot_ match the _value_ the digital output pin will toggle once per execution cycle of the method. Can be used to flashing light or similar cases.

```C
DigOutToggle(U8 pin, U8 value, U8 slot);
```