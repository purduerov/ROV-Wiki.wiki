# X13 Electronics Stack
### aka v2 stack of _Triton_.

_Part of [Electrical](Electrical)_

[SID](https://app.diagrams.net/#G17_2jq4fHegklEKAir-AULm1paMONq0w1)  
[Git Repo](https://github.com/purduerov/X13-Super)  
[Embedded Repo](https://github.com/purduerov/X13_Embedded)

|   | Architecture Overview |
| ------------- | ------------- |
| Vehicle  | X13, ROV _Triton_ |
| Leads | Grant Geyer, Scott Hotchkiss |
| Heads | Read Hedl (Power), Katherine Sandys (Logic), Conner Swift (Embedded), Ryan Pearson (fall before graduating) |
| Predecessors | [X12, ROV _Triton_ Stack v1](X12-Electronics-Stack) |
| Successors | TBD |
| Success?  | Yes, but with minor flaws |

Boards:
* 2 x [Bricks Boards](X13-Bricks-Board)
* [Power Distribution](X13-Distribution)
* [Power Conversion](X13-Conversion)
* [Backplane](X13-Backplane)
* 3 x [QuadESC Controllers](X13-Quad-ESC-Controller)
* 3 x [QuadESC Adapters](X13-Quad-ESC-Adapter)
* Pi Shield
* [Solenoid Board](X13-Solenoid)
* Camera Boards

### Summary
The X12 stack laid a clear path for the X13 stack, motivations for improvements, and experience in
designing and assembling boards in _Triton_'s power box.

Notable improvements:
* Connectors over-spec'ed for the need current (30A on the 48V line, 100A on the 12V line)
* Smaller, streamlined conversion board for better accessiblity
* Backplane and Distribution could each be removed independently of each other *
    * \* Distribution couldn't because of the protrusion of the subconn
* ESC Controllers were separated from the ESC adapters for easier routing, connecting, re programming,
and modularity.
* Solenoid board moved to power box for easier access and a smaller enclosure
* SMBus and UART for reading data from the quarter power bricks and Lumenier Quad ESCs respectively
* And many more. See each boards' page for it's specific improvments.

### Issues
The split of the Quad ESC board into a dedicated controller and adapter board came later than I'd care
to mention here. The split proved very beneficial, but some issues such as assembling the stack with 3
ESCs and the heights of distribution and backplane did arise.

The team continued trying to use Nano Pi Duos for cameras that would connect to the switch and be
powered with Power over Ethernet (PoE). After Scott's research for the X12 switch with running PoE
over a Binder cable (resulting in PoEoB), the team began pursing BWEAP: Binder With Ethernet And
Power. This was done as 5V sources were easily available in the power box and could power the nano
pis directly without a second board in the camera enclosure. However, faulty panel jacks delayed
full system use of BWEAP and eventually killed the Nano Pi duos. With the semiconductor chip shortage,
more could not be ordered. A USB borescope was added to the logic tube Pi for a second camera view.
The team briefly pursed using a Nano Pi Neo Core to stream several USB borescopes, before that too
was damaged. Eventually, a second raspberry pi was adding to the power box to stream 4 Teslong USB
borescope cameras. The cameras proved mostly reliable and the USB signal was fine. With all four
streaming full 1080p streams, bandwidth limitations of the Pi and Tether ethernet cable were
encountered resulting in some streams dropping.

The stack was also characterized by overfully fearful expectations of current that lead to
overdesigning the system. Theroetically, the tether was limited by a 30A fuse, the bricks could
output 50A each (de-rated to 90A when together in parallel), the ESCs could consume 45A, the
Raspberry Pi could draw 3A, and the Nano Pis could draw 2A. Late in the spring, things were
measured with a multimeter, power supply, or the upgraded ~~death~~ life box. The actual currents
were ~10 A burst and 7-8A sustained on the tether when moving with maximum thrust (figures to ~40A
burst and 30A sustained on 12V) and 1.1A for the Raspberry Pi (with proper ffmpeg streaming). When
running more intense transcoding on ffserver, the current draw increase 0.15-0.2 A. The borescopes
that were ultimately used consumed 0.1-0.2 A of current (5V). This resulted in an overspec'ed 12V
wires and 5V buck converter, among other things.

## Tech Report
ROV Triton’s electronics iterated upon the electronics designed for the 2020 competition, but with
improvements to modularity, accessibility, reliability and power delivery. The ROV control starts
with the surface base station which includes the pilot’s computer, monitor, and gamepad. An
Ethernet cable and the 48-V power supply comprise the electrical connection in the tether. Both
cables plug into the rear of the Power Box. A Category 6 Ethernet cable is used to provide noise
immunity alongside high data through for low latency and six camera streams. 48 V is delivered to
the power box using two 2.05-mm diameter marine-grade wires with an in-line 30-A fuse.

The electronics are housed in two separate enclosures. The Raspberry Pi, Pi Shield, and Pi Camera are
in the Logic Tube and the remaining PCBs in the Power Box: two Power Bricks Boards, the Distribution
Board, the Power Conversion Board, the Backplane Board, the Solenoid Board, three ESC Controller Boards,
three ESC Adapter Boards, and a five-port Ethernet switch. This division provides noise isolation and greater
accessibility for the Pi-related electronics. The boards in the Power Box are split into two vertical stacks
to provide modularity and access to the most frequently removed boards. The Power Brick Boards produce
a nominal 12 V for thrusters and solenoids, and the Power Conversion board produces both 5 V and 3.3
V for logic electronics. The power and signals from these boards are routed through the Distribution Board to the Backplane, which interface to the remaining PCBs:
ESC Controller, ESC Adapter, and Solenoid. The Backplane also routes the signals to the appropriate
panel jacks on the Power Box to connect to other enclosures.

The Ethernet cable goes directly to an onboard Ethernet switch then connects to the primary
Raspberry Pi for control and sensor and the secondary Raspberry Pi for additional camera feeds. Both
are supplied with 5 V produced by the Power Conversion board. The Pi Shield also communicates
with the ESC Controller Boards and Solenoid Board with the reliable Controller Area Network
(CAN) bus. All printed circuit boards were designed and populated in house by the Proven Robotics
Electrical Department using EAGLE excluding the Raspberry Pi, ESCs, solenoid latches, borescopes,
and Ethernet switch.

# Pictures:
![]()

