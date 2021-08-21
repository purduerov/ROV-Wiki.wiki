# X13 Electronics Stack
### aka v2 stack of _Triton_.

[SID](https://app.diagrams.net/#G17_2jq4fHegklEKAir-AULm1paMONq0w1)
[Git Repo](https://github.com/purduerov/X13-Super)
[Embedded Repo](https://github.com/purduerov/X13_Embedded)

|   | Architecture Overview |
| ------------- | ------------- |
| Vehicle  | X13, ROV _Triton_ |
| Leads | Grant Geyer, Scott Hotchkiss |
| Heads | Read Hedl (Power), Katherine Sandys (Logic), Conner Swift (Embedded), Ryan Pearson (fall before graduating) |
| Predecessors | [X12, ROV _Triton_ Stack v1](X12-Electronics-Stack)  |
| Successors | TBD |
| Success?  | Yes, but with minor flaws |

Boards:
* 2 x Bricks Boards
* Power Distribution
* Power Conversion
* [Backplane](X13-Backplane)
* 3 x [QuadESC Controllers](X13-Quad-ESC-Controller)
* 3 x [QuadESC Adapters](X13-Quad-ESC-Adapter)
* Pi Shield
* Solenoid Board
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
encountered resulting in some streams droppping. 

# Pictures:
![]()
