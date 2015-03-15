# Data Structure for Interconnection

The Data Structure is an arrangement of the information  defined into the MaCaco that drives the communication between different nodes. A value into a Data Structure assumes a different meaning depending on its position in the structure, giving a common interpretation to all other devices that has access to that data.

The Souliss protocol is based on MaCaco that defines both an event-based protocol and a data structure, this let all Souliss enabled devices to share data. Listed as Interfaces are available additional protocols like [HTTP/XML and UDP/XML](XML_Interface), these are also based on the same data structure.

## MaCaco Shared Memory Area

The data structure (called *MaCaco Shared Memory Area*) from the user point of view is split in three sub-areas:

![](https://lh4.googleusercontent.com/-40UliMd4skY/UYU7TpWoOlI/AAAAAAAAAWo/NQJAB-vOwqA/s800/!MaCaco%2520Data%2520Protocol.png)

* TYPICAL LOGIC (in short TYPICAL) : It's a logic or a functionality that is standard for a generic type of device, representing a physical appliance (ie. sensors, lights, or a gate motor, etc.). It is addressed with an unique *identification number*. These identification numbers and the logic associated to a Typical are not defined in MaCaco, but at the application level. In the Data Structure an area for holding the defined Typicals is allocated.

* INPUT : It's the area of the Data Structure holding incoming information from other nodes or application within the same node. Data included in the inputs are processed at the application level with [API](SoulissAPI) calls.

* OUTPUT : It's the area of the Data Structure containing output information to other nodes or application within the same node, output data are inserted and handled at application level.

* SLOT : A slot is a partition of the Data Structure, each sub-area (Typical, Input, Output) is split in SLOTs. At the application level slots are assigned to logics or functionality, mapping devices to each one of these slots. Complex typicals (like air-conditioners and RGB lights) require more than one SLOT.

The previous diagrams shows the structure of the MaCaco Shared Memory Area and its interaction at the application level. The TYPICALs are defined by the application during `setup()` call, this declares which devices are located into that node at which SLOT. During sketch `loop()` main function, the INPUTs are written by the communication protocol (or the local IOs), are then processed by the logics, and the result is finally stored into the OUTPUT slots. Those are available through the communication protocol to any other node in the network. 

![](https://lh5.googleusercontent.com/-8smV43kyieU/UYU7TjxVt2I/AAAAAAAAAWk/2lpDKgdhj6k/s800/SLOTs.png)

Each device is assigned to a SLOT, so that a portion of the memory area (the same one) is assigned to all three sub-areas. So, if we write a command in the INPUT of SLOT number 0, the result will be written in the OUTPUT area of the same slot number. The identification of the object type is done via the same slot number in TYPICAL memory area.

![](https://lh3.googleusercontent.com/-R8IaIAjSaOc/UYU7Tq5jE7I/AAAAAAAAAWs/6Xbcv6i_rYQ/s800/Typical.png)

### A small example
Suppose to setup a node with a single lamp you want to control. At first, setup() function is used to insert the TYPICAL with its unique number that identifies the object lamp; this number is the same for all lights that behave in the same way and is not relevant to the position of the lights in our environment. 

```C
#define SLOT_ LIGHT1	0			
#define SLOT_ LIGHT2	1			

// Set the typical logic to use, T11 is a ON/OFF Digital Output with Timer Option

Souliss_SetT11(memory_map, SLOT_LIGHT1);
Souliss_SetT11(memory_map, SLOT_LIGHT2);
```

Writing a command in the INPUT assigned for that lamp will result in a command, no matter from where this is coming. The code below attaches hardware PIN 2 and 3 to relevant slots, so that inputs on those pins are translated to toogle (ON / OFF) commands:

```C
// Use Pin2 as ON/OFF command
Souliss_DigIn(2, Souliss_T1n_ToogleCmd, memory_map,SLOT_LIGHT1);	
			
// Use Pin3 as ON/OFF command
Souliss_DigIn(3, Souliss_T1n_ToogleCmd, memory_map, SLOT_LIGHT2);	
```

An external node can force inputs using the communication protocol, if on another node is used a RemoteInput() command, that node will control the lights.

```C
Souliss_RemoteInput(network_address_1, SLOT_LIGHT1, Souliss_T1n_ToogleCmd);
```

To execute the input command is used a logic, that is included in the Souliss APIs
```C
// Execute the logic
Souliss_Logic_T11(memory_map, SLOT_LIGHT1, &data_changed);
Souliss_Logic_T11(memory_map, SLOT_LIGHT2, &data_changed);
```

To have effect the OUTPUT shall be attached to an IO of the board, so that the actual state of the light is translated to real commands to lamps as objects. In this case they are mapped to PIN 8 and 9.

```C
// Use Pin8 as output on the electrical load
Souliss_DigOut(8, Souliss_T1n_Coil, memory_map, LIGHT1_NODE1);	

// Use Pin9 as output on the electrical load
Souliss_DigOut(9, Souliss_T1n_Coil, memory_map, LIGHT2_NODE1);	
```

While using the Souliss communication protocol (MaCaco) the memory area is simply identified with the SLOT numbers, a direct mapping is provided for other Interfaces.