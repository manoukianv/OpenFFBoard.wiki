# Goal of interface
Using a Vesc Controller from vedder to drive de BLDC motor like MIGE of others.
Connection between OpenFFBoard and the vesc is done with a CANBus.
CANBus is used to send torque command to the VESC, get Status and get Vesc Encoder Position.

# Hardware
## BOM
1. 1 Vesc: 4.12 or a vesc 4.20 are tested (from flipky) but others hardware would works
1. 1 CANBus transceiver: TJA1051 works well ( CJMCU-1051 )
1. wiring

## Wiring
|OpenFFBoard|TJA1051|VESC|
|VCC|TJA1051|VESC|
|VCC|TJA1051|VESC|
|VCC|TJA1051|VESC|
VCC

GND 
RX CAN ()  <---------->
TX CAN ()
S      ()
NC