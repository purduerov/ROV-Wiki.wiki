# X12 Solenoid board

IMAGE OF PCB, potentially including its place on the relevant ROV

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | X12, ROV Triton, with link |
| Contributors | Alex Wilson, Katherine Sandys |
| Predecessors | X11 Solenoid board, X6 something maybe? |
| Success?  | Yes! |

[Architecture Link](X12-Electronics-Stack)   
[SID Link](https://drive.google.com/file/d/1RsqTKRdgTUFQarcX1mFVg6cKXVH8lQmE/view?usp=sharing)  
[REPO Link](https://github.com/purduerov/X12-Solenoid-Board/tree/master)

#### What purpose does this board serve?
* Toggles solenoids based on incoming CAN packets.

#### To what boards (or enclosures etc) does it connect?
* Housed inside the solenoid enclosure
* Connect to the backplane in the power box via a binder cable
* Solenoids plug directly into the board

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)
* Make it small and make it fit

#### What changes were made to your board from the previous year(s)?
* Solenoids were changed to 12V solenoids from the 24V ones in X11, so the boost converter was removed
* Solenoids were driven by H-bridges then a transistor array instead of discrete mosfets or a shift register

#### What factors affected your board outline?
* The tiny bit of space that mechanical gave for the board (and even less where connectors could be)

#### What reference materials did you use for circuits? (Provide links to these)
* [ULN2003AD](https://www.ti.com/lit/ds/symlink/uln2003a.pdf) Datasheet
* [Split CAN Termination](https://e2e.ti.com/blogs_/b/industrial_strength/posts/the-importance-of-termination-networks-in-can-transceivers)

#### What is the throughput of your board (power, data/speeds, etc)?
* Supports 500mA per solenoid (V2)
* CAN at whatever

#### Why did you pick certain components for your board? (If you don't know the answer/were told, now is a great time to ask)
* H-bridges so they could drive the solenoids in either direction (see below for more info on why that was wrong)
* [ULN2003AD](https://www.ti.com/lit/ds/symlink/uln2003a.pdf) transistor array since it could support 7 outputs
and sink 500 mA each. It was able to be driven by the microcontroller and had flyback diodes for when the solenoids
turned off.
* [Phoenix Contact PTSM](https://www.digikey.com/en/products/detail/phoenix-contact/1778573/2625537) connectors
because they are bae. The [spring cages](https://www.digikey.com/en/products/detail/phoenix-contact/1778858/2625558)
can be wired without a crimp and the wires can be disconnected. They are keyed too!  

#### What issues did you have with your board (in both design and assembly)
* Routing was _**real**_ tight
* Soldering some things was a little tricky

#### How did you go about integrating with mechanical? What changes did you make?
* Trimmed programming headers to fit under the solenoids
* Added a second mounting hole in V2
* User an actual 6-32 clearance hole on V2

#### Other notes: what else about your board should be mentioned?
* When some X12 boards were reordered for ongoing maintenance of the X12 stack while the X13 stack was in development,
the V2 board was sent out to test the transistor array that was going to be used and to use better connectors.
* It was annoying to add CAN termination to the powerbox when the solenoid board or enclosure wasn't ready. This is one
of the benefits of moving the board to the powerbox in the [X13 stack](X13-Electronics-Stack) so that termination was
on the backplane.     

#### What errors/mistakes were made?
* The 12V->3.3V buck converter was flipped on V1 of the board
* Standard headers were used everywhere which proved difficult to connect to. In V2, phoenix contact PTSM
connectors were which which are easy to wire up and a keyed.
* (Minor) the reset switch footprint had the pads rotated 90 degrees (fixed in V2)

#### If you had to do it over again, what might you change?
* Would've tested the solenoids before designing the circuit. Initially it was thought they would allow
air flow in one direction when powered one way and woudl allow airflow in the opposite direction when
powered the other way. **However**, they simply had a unpowered state and a powered state (independent
of which way the were powered). So the H-bridges weren't necessary on the high side and all functionality
was consolidated to a single transistor array

#### What did you do that was spot on?
* Transistor array worked very nicely
* PTSM connectors were great


#### Calculations

#### Links
Any addition links if relevant

#### Side Notes
- Any fun side details

#### Keywords
Search keywords.

#### Tech Report Paragraph
_Summarize the first three questions above into a paragraph for our technical report_

#### Pictures
