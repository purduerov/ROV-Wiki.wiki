# Board Name

IMAGE OF PCB, potentially including its place on the relevant ROV

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | {X14, ROV **Sub-Optimal**} |
| Contributors | {Brandon Pham} |
| Predecessors | {X13-Bricks} |
| Success?  | {} |

[Architecture Link](X_-Electronics-Stack)  
[SID Link]()  
[REPO Link](https://github.com/purduerov/X14-Power-Bricks)

#### What purpose does this board serve?

#### To what boards (or enclosures etc) does it connect?

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)

#### What changes were made to your board from the previous year(s)?

#### What factors affected your board outline?

#### What reference materials did you use for circuits? (Provide links to these)

#### What is the throughput of your board (power, data/speeds, etc)?

#### Why did you pick certain components for your board? (If you don't know the answer/were told, now is a great time to ask)

#### What issues did you have with your board (in both design and assembly)

#### How did you go about integrating with mechanical? What changes did you make?

#### Other notes: what else about your board should be mentioned?

#### What errors/mistakes were made?

#### If you had to do it over again, what might you change?

#### What did you do that was spot on?

#### Calculations

#### Links
Any addition links if relevant

#### Side Notes
- Any fun side details

#### Keywords
Search keywords.

#### Tech Report Paragraph
The Backplane routes signals throughout the ROV, it receives 12 V, 5 V, 3.3 V from the Distribution Board. It then sends those power rails along with other signals such as the data lines from the Bricks Boards and the CAN bus to the ESC Adapters, the ESC controllers, and the Pi Shield. To ensure enough current for the ESCs, 12 AWG wire was soldered directly to the board for the 12-V line.  Due a lack of space in the power box, the solenoid board and its respective signals were condensed to the Pi-Shield. 

#### Pictures
