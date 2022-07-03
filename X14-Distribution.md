# Board Name

IMAGE OF PCB, potentially including its place on the relevant ROV

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | X14, ROV _Sub-Optimal_ |
| Contributors | Raghav Kumar |
| Predecessors | X13-Distribution |
| Success?  | {} |

[Architecture Link](X__-Electronics-Stack)  
[SID Link]()  
[REPO Link](https://github.com/purduerov/X14-Distribution)

#### What purpose does this board serve?
The Distribution board takes input from the tether and after converting the input to the necessary voltages it distributes the power to the Backplane, Bricks boards, and the Power Conversion board. The signals on the board are just power signals of 48V (from tether), 3.3V, 5V and 12V. There are logic signals from the bricks that are sent to the backplane, the clock signal, the data signal, the alert signals, and the C2 signals. The board also sends the ON/OFF signal to the bricks telling them to turn on or off. This is done by the ON/OFF circuit which was fixed for this year's ROV.

#### To what boards (or enclosures etc) does it connect?
It connects to the tether, the power conversion, the bricks boards, and the backplane. The tether has two 3-pin connectors on the top left side of the board. One of those connectors connects to ground, and the other connects to 48V. The power conversion board is connected by 2 connectors (one 4 pin, and one 6 pin) that also hold it up. It has 12V going in on the top side of the board, and the converted 3.3V and 5V signals come back through the bottom connector. The bricks have new SAMTEC PESC connectors that use 4 blades for more current carrying capability, and 12 data pins. The Backplane is connected to the distribution board through two separate connectors, one power connector (60 pins) that sends 100A at 12V, and another much smaller connector (14 pins) that sends 3.3V, 5V and some logic signals.

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)
I made sure to use the top half of the board for 48V, and the bottom half for 12V. For the most part, ground was only on the bottom side of the board.  The isolate values of the polygons were kept at atleast 20 mils. The routing for both the bricks boards were made to be as similar as possible as this was the easiest way to do the routing while making sure that the board looks presentable. When designing the board, I had to consider the positions of the bricks boards and the power conversion board relative to this one, and had to place components in ways that would not obstruct them.

#### What changes were made to your board from the previous year(s)?
The bricks, power conversion, and backplane logic connectors were changed. The tether connector was split into two separate connectors, one for ground and one for 48V input. The MOSFET circuit used to turn on LEDs indicating whether the bricks were on were changed from using n-MOSFETs to using p-MOSFETs. A new ORing Schottky diode combination was used to send 12V to the Power Conversion board.

#### What factors affected your board outline?
The shape of the box was the main factor that affected the board outline. It has a lot of things on it, and that required it to be one of the biggest boards in the stack. It has a curved corner on the top left and a square cutout on the top right to  make it fit the box better.

#### What reference materials did you use for circuits? (Provide links to these)
I mostly just referred to the X13-Distribution board for the schematics. For routing the board I just went by what felt right. The on/off LED circuit wasn’t working on the X-13, so I used LTSPICE to simulate the circuit for testing and found out that it would work if the type of MOSFET was switched from n-channel to p-channel.

#### What is the throughput of your board (power, data/speeds, etc)?
This board takes an input of 48V, up to 30A from the tether. It sends the input to the two bricks which then send back 50A each at 12V. This 12V signal is sent to the Backplane through the power connector, but some of the 12V is sent to the Power Conversion board, which returns around 3A at 5V and around 1A at 3.3V. These power signals (3.3V, and 5V) from the power conversion board are sent to the backplane through the backplane logic connector. The board also outputs a clock signal, 2 alert signals, 2 C2 signals (one for each brick), and a data signal. All the logic signals mentioned above come from the bricks, and are sent to the Backplane through the backplane logic connector. A final data signal is sent out from the board to the bricks through the bricks connector. It sends out the ON/OFF signal from the ON/OFF circuit which tells the Bricks whether or not to turn on (This is not a data line, it only has high or low values. It turns on as soon as the tether is connected and turns off when the tether is disconnected).

#### Why did you pick certain components for your board? (If you don't know the answer/were told, now is a great time to ask)
The schottky diodes to send the 12V signal to the conversion board were chosen for their low forward voltage. The new PESC connectors to the bricks were chosen because the old connectors were too bulky. These particular connectors were chosen because these are the only ones that were able to meet the current carrying requirements, while still having enough pins for data signals. The tether connector was split in two to make it easier to solder. The particular tether connector chosen was the same type as the previous board, except that it was two separate 3-pin connectors instead of a single 6-pin connector. The conversion board connector was changed as we are sending 12V to the conversion board instead of 48V like last year. The two connectors for the conversion board were selected so that the top and bottom sides of the conversion board had almost the same number of pins (4 and 6 respectively). This was done so that it could be adequately supported by just the connectors. 
The p-MOSFETs were chosen in place of the n-MOSFETs because the LED indicators for the bricks only worked in simulations with p-MOSFETs.
Include links to components for future reference
   https://www.onsemi.com/pdf/datasheet/ss19-d.pdf (Schottky Diode)
   https://www.infineon.com/dgdl/irlml5203pbf.pdf?fileId=5546d462533600a40153566868da261d (p-MOSFET used in ON/OFF indication circuit)

#### What issues did you have with your board (in both design and assembly)
The diodes on the on/off circuit were hard to solder because the thermals on that part of the board weren’t very well done, leading to me having to heat up that part of the board a lot more than the diode could possibly handle. 
Routing the data signals across the board from the left brick connector to the backplane logic connector was troublesome because of the way I had positioned the Bricks connectors initially. One way to overcome this would have been to plan out my board design a bit more before starting.

#### How did you go about integrating with mechanical? What changes did you make?
I had to make sure that the mounting holes were on the right place on the board so that it could be put in the box properly.

#### Other notes: what else about your board should be mentioned?
There’s no other noteworthy thing to mention

#### What errors/mistakes were made?
The Bricks connectors were flipped around by mistake due to some communication errors with the person making the Bricks boards, this wasn’t too hard to fix, and so was done promptly.

#### If you had to do it over again, what might you change?
I would try to plan out the routing of the board a little bit more before I start in order to make the board look a little better. This time I planned out the broad strokes but for the details I simply made it up as I went along, but I think that I should have planned it out a bit more before I started. If I had more experience, it probably wouldn’t have been a problem. I would also change the placement of the Backplane Logic connector to the other side of the board as that would make routing the data signals significantly easier. However, this would have to be done after consulting with whoever designs the Backplane

#### What did you do that was spot on?

#### Calculations
I didn’t perform any calculations. The values from the previous board already worked. I only simulated the Bricks LED indicator circuit since that wasn’t working properly. This fix was only a component change from n-MOSFETs to p-MOSFETs, and thus didn’t require any more calculation. This was done because this circuit wasn’t working on the X-13, so after running a simulation on LTSPICE, it was decided to switch the MOSFET type.


#### Links
Any addition links if relevant

#### Keywords
Search keywords.

#### Tech Report Paragraph
As the name suggests, this board takes input from the tether and distributes the power to the other boards on the stack. It connects to the tether where it receives 48V, the Backplane Board, the Power Conversion Board, and both Power Bricks Boards. The Power Bricks Boards are sent 48V and return 12-V and data signals. The Power Conversion Board receives 12V and outputs 3.3V and a nominal 5V. The Backplane is sent two 12-V lines: one solely to power the thrusters, and another to trigger solenoid valves. These are kept separate to isolate back-emf and noise generated by each of the intended loads. In order to make the routing easier, the top half of the board was used for 48V and the bottom half for 12V. 

#### Pictures
