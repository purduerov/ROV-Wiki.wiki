# CAN

_Part of [Communication Protocols](electrical-comm)._

| Property | |
| ---- | ---- |
| Use | Communication between microcontrollers |
| Wires | 2 - CAN High and Low (also TX and RX to/from transceiver)
| Clock | No clock |
| Drive | Differential |
| Bus | Yes |


CAN stands for Controller Area Network. It was developed in the 1980s for automotive use
to meet the specific demands of vehicle systems. It has since undergone several revisions
and expanded to many other uses, a testament to its many advantages.

I recommend you first read and understand [I<sup>2</sup>C]() as it is often worthwhile to compare
CAN to it and I will do so frequently.

CAN is designed to function in a high noise environment with multiple devices trying to talk
at the same time with different levels of priority. Another focus of the design was a singular
bus so it would be easy to connect new devices or to tap into it and debug.

#### Wiring
The CAN bus itself has a CAN High and CAN Low wire which make up a differential pair. At each
end of the bus, there is a 120 Ohm terminating resistor between the two to prevent signal
reflections. An improved version (which we use) has two 60 Ohm resistors with a capacitor between
the resistors and ground in place of the single 120 resistor. The CAN High and Low signals are
driven by dedicated CAN transceivers. Devices like microcontrollers and raspberry pis will talk
to these transcievers with through a CAN TX and CAN RX signal, either directly or indirectly with
an IC like the [MCP2515](). Differential signals are more noise immune so it is important to
keep the traces close on a PCB with minimal space in between and keep wires close, ideally twisted.
Both should be kept close to the same length to avoid skew.


#### CAN Messages
CAN messages are transmitted on the bus with 1s (dom/rec) and 0s (dom/rec). When a transceiver
does not drive the CAN lines high and low and leaves them floating, the termination will
bring them to the same voltage of half VDD; this is known as a recessive bit. When a
transceiver drives high high and low low, a dominant bit is put on the bus. Dominant bits
will dominate (for lack of a better word) recessive bits and be put on the bus. This allows for
multiple devices to try to talk on the bus without fighting each other and causing damage. This
is similar to the open drain nature of I<sup>2</sup>C and the address resolution phase of it.


CAN messages have several components:
* ID - Unlike I<sup>2</sup>C where each IC on the bus has it's own ID, each CAN _message_ has its
own ID. Much like I<sup>2</sup>C, multiple bus transactions may be started at the same time,
and the XXXXXX address will "win" due to more dominant bits. Addresses are XX bits in regular CAN
and 29? bits in extended address CAN.
* Data - 8 bytes of data are sent in every CAN message.
* CRC - 
* ACK - Unlike I<sup>2</sup>C where a slave device which the address ACKs to confirm they got
the message, every device on the CAN bus ACKs a message to indicate the message was sent
correctly and they received it. Remember, messages have IDs, not ICs.
* (other)

**Bit stuffing**: In any --------------------


## ROV's Use of CAN

##### IDs / addresses
| ID | Use |
| --- | --- |
| 0x201-0x203 | ESC control messages from Pi 1-3 |
| 0x204 | Solenoid control messages from Pi |
| 0x206 | ESC control messages to an ESC not in the system |
| 0x301-0x303 | ESC telemetry info from microcontrollers |


References:
* [CAN Bus page on Wikipedia](https://en.wikipedia.org/wiki/CAN_bus) 
