# Introduction #

In Souliss the logics that drive your lights, curtains, LED, and others are pre-configured into so called Typicals. A Typical is a logic with a predefined set of inputs and outputs and a know behavior, are used to standardize the user interface and have a configuration-less behavior.

Once an user interface is started it ask the list of Typicals, each node reply with a list of available ones in the current setup, so that the user interface knows for each node the available functionality.

[SoulissApp](SoulissApp) collects the Typicals at time of building the database, after a list of all functionality are available for remote control.

## Group of Typicals ##

The Typicals are grouped in 5 collection

| Group name | Description |
|---|---|
| T1n | Contains all Typicals from T11 to T1F. Is used for Lights, Door and Gates |
| T2n | Contains all Typicals from T21 to T2F. Is used for motorized garage door and curtains |
| T3n | Contains all Typicals from T31 to T3F. Is used for temperature control |
| T4n | Contains all Typicals from T41 to T4F. Is used for anti-theft and anti-intrusion integration |
| T5n | Contains all Typicals from T51 to T5F. Is used for analog measurements |

### Lights, Doors and Gates (T1n) ###

| Name | Description |
|---|---|
| T11 | Typical 11 : ON/OFF Digital Output with Timer Option |
| T12 | Typical 12 : ON/OFF Digital Output with AUTO mode |
| T13 | Typical 13 : Digital Input Value |
| T14 | Typical 14 : Pulse Digital Output |
| T15 | Typical 15 : RGB Light |
| T16 | Typical 16 : RGB LED Strip |
| T18 | Typical 18 : ON/OFF Digital Output (Step Relay) |
| T19 | Typical 19 : Single Color LED Strip |
| T1A | Typical 1A : Digital Input Pass Through |

### Motorized Garage Door and Curtains (T2n) ###

| Name | Description |
|---|---|
| T21 | Typical 21 : Motorized devices with limit switches |
| T22 | Typical 22 : Motorized devices with limit switches and middle position |

### Temperature Control (T3n) ###

| Name | Description |
|---|---|
| T31 | Typical 31 : Temperature control with cooling and heating mode |
| T32 | Typical 32 : Air Conditioner |

### Anti-Theft and Anti-Intrusion Integration (T4n) ###

| Name | Description |
|---|---|
| T41 | Typical 41 : Anti-theft integration (Main) |
| T42 | Typical 42 : Anti-theft integration (Peer) |

### Analog Measurements (T5n) ###

| Name | Description |
|---|---|
| T51 | Typical 51 : Analog input, half-precision floating point |
| T52 | Typical 52 : Temperature measure (-20, +50) °C |
| T53 | Typical 53 : Humidity measure (0, 100) % |
| T54 | Typical 54 : Light Sensor (0, 40) kLux |
| T55 | Typical 55 : Voltage (0, 400) V |
| T56 | Typical 56 : Current (0, 25)  A |
| T57 | Typical 57 : Power (0, 6500)  W |
| T58 | Typical 58 : Pressure measure (0, 1500) hPa |

## Use of Typicals Logic ##

As per [Data Structure](Data Structure) each logics (Typicals) is associated to a slot (one or more than one) from where it gets the inputs value and set the output ones.

As general syntax is only required to specify the slot,

```C
Set_T16(slot)	
Logic_T16(slot)
```

The !Logic_T16 when executed will read input data from the relevant input _slot_ number and will place the result on the relevant output _slot_ number.
Send a command to a logic on _slot_ means write on the relevant input slot using the [SoulissAPI](SoulissAPI) like _DigIn_, _DigInHold_ and others.

The user interface need to know the typical number and the relevant _slot_ in order to have the list of available commands that can be send and the input _slot_ where those have to be written.