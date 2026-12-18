# PONG Harness Board


This project is an adaptor board for the original Sygyzy PONG PCB. It is meant to remove the need for a solder lug-end edge connector and ribbon cable (standard in original cabinets) in order to interface with the transformer, reset switch, A/V, and paddle controllers via VH Quick Connects and purpose-built phono jacks.

![Board Front](./img/front.png)
![Board Back](./img/back.png)

This board allows mounting of a 22 position PC pin card edge connector, with direct trace connections to Keystone 577 video & audio RCA jacks, and labelled VH terminal blocks for a chassis mount transformer, panel mounted push switch, and both paddle controllers. This board can be plugged directly into an original Atari PONG PCB and makes for easier cable management.

Because I assume this board would only be used for hobbyists, I have not included the pin 15 antenna connection, which was originally an anti-cheat mechanism to mitigate user-generated static discharges, which could allow for unpaid games. If you would want the antenna function on this board, you can solder a wire to pin 15 and connect the other end to the antenna

I have also refrained from putting an on-board reset button, as I also assume that hobbyists would mostly opt to keep their PONG PCBs in an enclosure of some kind, so it would be most useful for a button would be mounted on the enclosure instead

## Bill of Materials

### On Board

|QTY.|Part           |Description|
|----|---------------|-----------|
|2   |Keystone #577  |Vert. Phono Jack|
|4   |JST B3P-VH     |3 Pos. 156mil Header|
|1   |307-044-520-201| 156 mil 22 pos card edge connector|

### Off-Board

|QTY.|Part           |Description|
|----|---------------|-----------|
|1   |xxxxx          |8-0-8 C.T. 1P2S Transformer (See section below)|
|12  |SVH-41T-P1.1   |VH Crimp Terminal|
|4   |VHR-3N         | Housing for VH Terminals|
|2   |?              | 1k linear Potentiometer control as desired|
|1   |?              | Momentary push switch as desired|


## Transformer Specifications

The Pong transformer, to the best of my knowledge, is most likely a single primary, dual secondary center-tapped transformer, and my best guess it is an 8-0-8 or 9-0-9 arrangement