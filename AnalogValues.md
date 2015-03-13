# Introduction

Analog values are always represented as floating points, in order to save RAM half-precision floating point (2 bytes) is used to store and send the value over the network. 

The AVR math libs doesn't support half-precision floating point, so all math operation need single-precision (4 bytes) floating point.

## Read a value from an analog pin

Read a value from an analog pin and store it directly into the node can be done through _Souliss_!AnalogIn_ method, this read the analog input, convert and store it directly. The _scaling_ and _bias_ allow to convert the value as:

```C
storedvalue = (readvalue * scaling) + bias
```

```C
void Souliss_AnalogIn(U8 pin, U8 *memory_map, U8 slot, float scaling, float bias)
```

Once you have stored this value, you need to process it using a relevant analog [Typicals](Typicals), like T51.

## Import a single precision floating point

If you need to perform maths, read the analog value using _analogRead()_ from Processing/Arduino and then import the value using

```C
void Souliss_ImportAnalog(U8* memory_map, U8 slot, float* analogvalue)
```

## Send a analog value between nodes

Analog values shall be transferred as half-precision floating point, use _Souliss_!RemoteInputs_ to send the two output bytes directly into a T5n [Typicals](Typicals) of a destination node.

Use 

```C
U8 Souliss_RemoteInputs(U16 addr, U8 firstslot, U8 *commands, U8 numberof)
```

### An example

The following line of code send the analog value every time that is executed,

```C
Souliss_RemoteInputs(dst_addr, dst_slot, &memory_map[OUT+src_slot], 2);
```