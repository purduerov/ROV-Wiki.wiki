# X14 Pi-Shield

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | X14, ROV _Sub-Optimal_ |
| Contributors | Rachel Livesay |
| Predecessors | X13 Pi-Shield, X13 Solenoid |
| Success?  | {} |

[Architecture Link](X__-Electronics-Stack)  
[SID Link]()  
[REPO Link]( https://github.com/purduerov/X14-Pi-Shield)

#### What purpose does this board serve?
The Pi-Shield both powers the Raspberry Pi and connects the various sensors on the ROV to the Raspberry Pi. The solenoid board from last year has also been moved to the Pi-Shield, so the shield also hosts the circuitry to control them.

#### To what boards (or enclosures etc) does it connect?
The Pi-Shield connects to the backplane (Power, CAN, Solenoid Outputs) and the Raspberry Pi (Power, I2C, SPI).

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)
The first priority was to ensure that the various connections to the sensors were testable. The Pi-Shield also sits at the top of the stack, so the clearance from the top of the board to the lid of the box was important to keep in mind, this meant a few connectors had to be angled at 90 degrees rather than vertically into the board.
Other than that, I just kept most of the solenoid circuitry towards the bottom right portion of the board, as that portion of the circuit board used to have a cutout for the camera cable and has the most concentrated open board space, and tried to space out the headers a bit so they are more accessible.

#### What changes were made to your board from the previous year(s)?
The solenoid board from last year was incorporated into the Pi-Shield board to save space in the electronic stack, so a GPIO expander was added and the STM microcontroller was removed and all inputs and outputs were run through the open pins in the Pi instead.
We no longer have a Pi cam on the board, so the camera cables don’t run through the Pi-Shield board anymore. Last year, there was a slot cutout through the center of the board that allowed the camera cable to attach to the Pi, but this slot is no more. The components on the lower right section of the board have been shifted up and the components for the solenoid board have been put in the spot that has been freed up

#### What factors affected your board outline?
The only factor that affected the board outline was the outline of the Raspberry Pi, which is the cause for the divot in the top left corner of the board. Last year, there was a cutout for the camera cable which necessitated a slot in the middle of the board. This has since been taken out, and has allowed for more usable space on the board.

#### What reference materials did you use for circuits? (Provide links to these)

#### What is the throughput of your board (power, data/speeds, etc)?
The Pi-Shield receives 12V, 5V, and GND power supplies and CAN from the backplane, it sends CAN and Solenoid outputs back to the backplane. The Shield sends 5V, I2C, and SPI to the Raspberry Pi and receives I2C and SPI from the Pi.

#### Why did you pick certain components for your board? (If you don't know the answer/were told, now is a great time to ask)
The whole of the larger components on this board were carried over from X-13’s Pi-Shield and Solenoid board with very few replacements (minor exceptions include a jumper resistor that is on the board specifically so that nothing gets soldered to the pad), so very little decision making in this area was made by me.

#### What issues did you have with your board (in both design and assembly)
The only issues that arose during design and assembly were my inability to solder IC chips in a quick and effective manner. 
Also my inability to read notes that were on the schematic (see error/mistake section.)

#### How did you go about integrating with mechanical? What changes did you make?
We did have to change one of the connectors (wire from backplane to Pi-Shield) from a straight connector to a 90 degree connector due to the depth of the electrical box.

#### Other notes: what else about your board should be mentioned?

#### What errors/mistakes were made?
* Seeing as there were not many large changes being made to the schematic from X-13 to X-14, I made the mistake of directly coping over the X-13 schematic into the new X-14 file, this caused resistor values to not be copied over (same with capacitor values) which necessitated looking at the previous year’s schematic while attaching the resistors and was annoying. That should be fixed now, so no worries.
* I also accidentally soldered a 0 ohm resistor where there was not supposed to be a 0 ohm resistor which gave Read a headache and made him very mad at me, so be sure to read over the schematic beforehand and note which resistors are not to be soldered. The offending no-pop resistor has been replaced in the schematic with a jumper to avoid this problem in the future, but please just read the schematic notes in the future.

#### If you had to do it over again, what might you change?
In between v1 and v2, a GPIO expander was removed from the right side of the board, and the traces from that had to be routed to the Pi along the bottom of the board. It looks bad, please fix that next year. Make sure that the Pi GPIOs are near the other connector so we can avoid this stylistic mistake in the future.

#### What did you do that was spot on?

#### Calculations

#### Links
Any addition links if relevant

#### Side Notes
- Any fun side details

#### Keywords
Search keywords.

#### Tech Report Paragraph
The Pi-Shield both powers the Raspberry Pi and connects the various sensors on the ROV to the Raspberry Pi. The solenoid board from last year has also been moved to the Pi-Shield, so the shield also hosts a BJT array to control them. The Pi-Shield receives 3.3V and 5V power signals from the Backplane and sends the CANBus and Solenoid Control signals back to it. The Shield sends the Raspberry Pi 5V power, and communicates with I2C and SPI. Additionally, the Raspberry Pi sends 4 GPIO signals to the BJT array to control the solenoids. During the design of the board, priority went to keeping the CANBus signals side by side to ensure that they would function as a differential pair. This meant, however, that other data lines were routed around them. 

#### Pictures
