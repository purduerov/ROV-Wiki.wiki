IMAGE OF PCB, potentially including its place on the relevant ROV

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | {X12, ROV _Triton_, with link} |
| Contributors | {Melchor De La Garza, Grant Geyer} |
| Predecessors | {X11 Backplane, X10 ?????} |
| Success?  | {Yes, after several revisions} |

[SID Link]()
[REPO Link](https://github.com/purduerov/X12-Backplane)

#### What purpose does this board serve?
The backplane houses several boards and routes power and communication signnals to their appropriate destinations.

#### To what boards (or enclosures etc) does it connect?
The backplane is in the power box. Inside the powerbox, it connects to the conversion board and 3 Quad ESC boards.
It has connectors for CAN and 5V power that go to the pi and pi shield in the logic tube, CAN and 12V connectors
for the solenoid board in the solenoid enclosure, and CAN debug and programming connections that go to capped
binder panel jacks.

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)
- Big Power for ESCs
- Route CAN with good methodologies for low noise
- Easy to use connectors
- Fit all boards
- Program micros on ESC boards

#### What changes were made to your board from the previous year(s)?

#### What factors affected your board outline?

#### What reference materials did you use for circuits? (Provide links to these)

#### What is the throughput of your board (power, data/speeds, etc)?

#### Why did you pick certain components for your board? (If you don’t know the answer/were told, now is a great time to ask)
(Include links to components for future reference)

#### What issues did you have with your board (in both design and assembly)

#### How did you go about integrating with mechanical? What changes did you make?

#### Other notes: what else about your board should be mentioned?

#### What errors/mistakes were made?
Pinout
ESC spacing
GND current
Connector sizes
Connector heights/facing

#### If you had to do it over again, what might you change?
(For this question and the previous one, go back to the board/schematic in eagle and either change them if it can be done quickly enough, or make a note for the future)

#### Links
Any addition links if relevant

#### Side Notes
- Any fun side details

#### Keywords
Search keywords.

#### Tech Report Paragraph
_Summarize the first three questions above into a paragraph for our technical report_

#### Pictures
