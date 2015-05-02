# Interact via Modbus #

The Modbus [interface](Interfaces) give access to data into the Souliss network via Modbus TCP/IP or RTU protocol. It support the [Persistance](Gateway) mode, so a node running Modbus can collect data from others in the network and provide them through this interface.

## Application Programming Interface ##

Once added the ```#include "conf/ModbusTCP-h"``` (or ModbusRTU.h), you need to add the Init and Interface API to your sketch

In the setup() after the Set of the typical logic used in the sketch

```C
Init_Modbus();
```

In the loop() into a FAST phase 

```C
Run_Modbus();
```

## Data Mapping 

The DataStructure of the nodes (aka memory_map) can be accessed directly bit-wise (coils or discrete inputs) or word-wise (holding registers or input registers) using the relevant Modbus functional codes, note that analog points if accessed as registers are always returned as floating point.

Once activated, the following mapping is available for registers and coils/discrete inputs:

```C
// Modbus Addresses Mapping for Registers
#define	REGISTER_MODBUS_START_ADDRESS        0x0000		
#define	REGISTER_MODBUS_END_ADDRESS          0x02FF
#define	REGISTER_MODBUS_MAX_AREA_SIZE        0x00FF
#define	REGISTER_INPUT_START_ADDRESS         0x0000
#define	REGISTER_INPUT_END_ADDRESS           0x00FF
#define	REGISTER_TYP_START_ADDRESS           0x0100
#define	REGISTER_TYP_END_ADDRESS             0x01FF
#define	REGISTER_OUTPUT_START_ADDRESS        0x0200
#define	REGISTER_OUTPUT_END_ADDRESS          0x02FF
```

```C
// Modbus Addresses Mapping for Coils
#define	COILS_MODBUS_START_ADDRESS           0x0000		
#define	COILS_MODBUS_END_ADDRESS             0x2FF0
#define COILS_MODBUS_MAX_AREA_SIZE           0x0FF0
#define	COILS_INPUT_START_ADDRESS            0x0000
#define	COILS_INPUT_END_ADDRESS              0x0FF0
#define	COILS_TYP_START_ADDRESS              0x1000
#define	COILS_TYP_END_ADDRESS                0x1FF0
#define	COILS_OUTPUT_START_ADDRESS           0x2000
#define	COILS_OUTPUT_END_ADDRESS             0x2FF0
```

For each type (input, typical and output) the first register match with the first slot of that area. The available addressing space is smaller than the required if running Souliss with standard number of nodes and slots, so you may have to reduce those number to match the addressing space.

The maximum addressing space is 0xFF so the MaCaco_NODES*MaCaco_SLOT should be less that.

## Configuration of the master as Modbus TCP or RTU

The configuration depend on the master used, here is shown the Wintech ModbusScan that is a Modbus for Windows PC, any other master can be used.

In case of Modbus TCP  the parameters to set are the [IP address](QuickConfiguration ) and the TCP port (by standard 502)

![](https://raw.githubusercontent.com/souliss/wiki-images/master/modbus/modbus1.png)

In case of Modbus RTU shall be selected the COM port of the board, and the USART baudrate, parity and stop as in the picture.

![](https://raw.githubusercontent.com/souliss/wiki-images/master/modbus/modbus2.png)

## Control two lights via Modbus

Once connected there is no care of RTU or TCP, as first step data are requested as registers (Holding Register or Input Register in Modbus). Starting from left there are INPUT, TYPICAL and OUTPUT that can be identified with the first register accessed.

Modbus protocol address register starting from zero, but list them starting from one. So there is an offset between the registers and what is listed.

For INPUT data we access address 0x0000 for 8 registers, each register is shown in hexadecimal format and is always zero. Writing a value will correspond to a command for the relevant slot, the available commands depends on the logic typical that runs in the board.

The TYPICAL from address 0x0100 for 8 register shown two 0x0011 that corresponds to lights, the relevant commands are in !Typical.h file

```C
// General defines for T1n
#define Souliss_T1n_ToggleCmd         0x01    // Toogle Command
#define Souliss_T1n_OnCmd             0x02    // ON Command
#define Souliss_T1n_OffCmd            0x04    // OFF Command
```

Using 0x01 as value the light will toogle from ON to OFF or viceversa, rathern 0x02 and 0x04 are direct ON and OFF commands.

The state of the light is available in OUTPUT from register 0x0200 for 8 register, in the picture both lights are ON, the meaning of each values is available in !Typical.h file

```C
#define Souliss_T1n_OnCoil            0x01    // Output Feedback ON
#define Souliss_T1n_OffCoil           0x00    // Output Feedback OFF
```

![](https://raw.githubusercontent.com/souliss/wiki-images/master/modbus/modbus3.png)

Data can be access as Coils or Discrete Inputs, in this case the values are shown as bits and commands shall be mapped in a bit-wise order. 

![](https://raw.githubusercontent.com/souliss/wiki-images/master/modbus/modbus4.png)