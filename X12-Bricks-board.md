# X12 Bricks Board

IMAGE OF PCB, potentially including its place on the relevant ROV

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | X12, ROV Triton, with link |
| Contributors | Naveen Vivek |
| Predecessors | X11 Bricks, X10 ????? |
| Success?  | Yes, with small flaws |

[Architecture Link](X12-Electronics-Stack)  
[SID Link](https://drive.google.com/file/d/1RsqTKRdgTUFQarcX1mFVg6cKXVH8lQmE/view?usp=sharing)  
[REPO Link](https://github.com/purduerov/X12-Power-Bricks/tree/UpdatedConnectors)

#### What purpose does this board serve?
* Connect bricks into the distribution board, while allowing them to be unpluggable in the event of failure.
* Pass on/off line and SMBus to bricks 

#### To what boards (or enclosures etc) does it connect?
* Distribution board
* Bricks should be thermal pasted to the bottom of the box, but were not

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)

#### What changes were made to your board from the previous year(s)?
* Added SMBus connections
* Used more pins and different placement of connectors

#### What factors affected your board outline?

#### What reference materials did you use for circuits? (Provide links to these)
[Bricks Datasheet](https://www.mouser.com/datasheet/2/632/DS_Q48SC12050-611323.pdf)

#### What is the throughput of your board (power, data/speeds, etc)?

#### Why did you pick certain components for your board? (If you don't know the answer/were told, now is a great time to ask)
* Aluminum bulk caps offer a large amount of capacitance (330 uF a piece) and are rated for 60V(?) so they can be used
on the 48V rail.

#### What issues did you have with your board (in both design and assembly)
* Soldering the brick "level" into the bricks boards was tricky

#### How did you go about integrating with mechanical? What changes did you make?

#### Other notes: what else about your board should be mentioned?

#### What errors/mistakes were made?
* Address resistor pins were left floating
* Connectors were not keyed

#### If you had to do it over again, what might you change?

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
