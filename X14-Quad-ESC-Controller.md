# X14 Quad ESC Controller

|  |  PCB Summary |
| ------------- | ------------- |
| Vehicle  | X14, ROV _Sub-Optimal_ |
| Contributors | Peter Sperry |
| Predecessors | X13 Quad ESC Controller|
| Success?  | {} |

[Architecture Link](X__-Electronics-Stack)  
[SID Link]()  
[REPO Link](https://github.com/purduerov/X14-ESC)

#### What purpose does this board serve?
The Quad ESC controller board serves as a communicator between the Backplane, the Raspberry Pi, and the * Lumenier ESCs located on the ESC Adapter board. CAN signals from the Pi, as well as programming signals and ESC IDs from the backplane are routed to the [STM32F042K6T6](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32F042K6T6/4815294) microcontroller on the board. From the STM, PWM control, Telemetry, and ADC are routed to the [Lumenier ESC](https://www.getfpv.com/lumenier-mini-razor-pro-4in1-20x20-f3-blheli-32-45a-2-6s-esc.html?utm_source=google&utm_medium=cpc&adpos=&scid=scplp11230&sc_intid=11230&gclid=CjwKCAjw2Jb7BRBHEiwAXTR4jYHbrerr3AThIkU3A8Zq9Xfmf3SWaj02VX7BGxuKOWXjuDA9lPLv4hoCviYQAvD_BwE) on the ESC Adapter board.
* The ESC Controller is a translator between the Lumenier ESCs, Backplane, and Raspberry Pi. Programming signals and CAN signals for the [STM32F042K6T6](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32F042K6T6/4815294) on the board come from the Backplane in the form of a 2x6 pin header. CAN signals are routed to the STM  as well. PWM from timer channels in the STM, ADC, and telemetry are routed to the [Lumenier ESC](https://www.getfpv.com/lumenier-mini-razor-pro-4in1-20x20-f3-blheli-32-45a-2-6s-esc.html?utm_source=google&utm_medium=cpc&adpos=&scid=scplp11230&sc_intid=11230&gclid=CjwKCAjw2Jb7BRBHEiwAXTR4jYHbrerr3AThIkU3A8Zq9Xfmf3SWaj02VX7BGxuKOWXjuDA9lPLv4hoCviYQAvD_BwE) on the ESC Adapter board.

#### To what boards (or enclosures etc) does it connect?
The ESC Controller connects to the Backplane via a 2x6 male header, Raspberry Pi via the same 2x6 male header, and the ESC Adapter via a [JST connector](https://www.digikey.com/en/products/detail/jst-sales-america-inc/SM08B-SRSS-TB-LF-SN/926714).

#### What priorities did you have in your design? What design considerations did you have? What methodologies did you follow? (routing a differential pair, keeping something separate for isolation, etc)
The only priority I had in the design was fitting all of the elements in the small space that I had. I had to consider the fact that parallel wires would cause a lot of disturbance between wires. I also had to make sure that the decoupling capacitors were doing their job to denoise the power before reaching the IC’s.

#### What changes were made to your board from the previous year(s)?
The change that were made was the presence of test points for signals from the STM - ADC, TLM_ESC, TIM_CH1, TIM_CH2, TIM_CH3, TIM_CH4. 

#### What factors affected your board outline?
The only factor that affected the board outline was the lack of space in the box for the board.

#### What reference materials did you use for circuits? (Provide links to these)
[LM358](https://www.ti.com/lit/ds/symlink/lm358.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1650459907015&ref_url=https%253A%252F%252Fwww.ti.com%252Fgeneral%252Fdocs%252Fsuppproductinfo.tsp%253FdistId%253D10%2526gotoUrl%253Dhttps%253A%252F%252Fwww.ti.com%252Flit%252Fgpn%252Flm358) Comparator

#### What is the throughput of your board (power, data/speeds, etc)?
Power is 3.3V, data are in the forms of CAN, timer channels - TIM_CH1, TIM_CH2, TIM_CH3, TIM_CH4, PWM control, telemetry, and ADC.  

#### Why did you pick certain components for your board? (If you don't know the answer/were told, now is a great time to ask)
The STM that we chose a long time ago has great programming ability, really good documentation, and it has the appropriate amount of pins for what we need. The op amp we chose, the [LM358](https://www.digikey.com/en/products/detail/texas-instruments/LM358DR/276658) was an easy, cheap choice to do the simple job of a comparator. The JST connector to the Lumineer ESCs is the connector type that the Lumineer ESCs use. The rest of the connectors are standard male headers. The 2x6 male header to the backplane was chosen because of its minimal overhead space so that the ESC is closest to the backplane.

#### What issues did you have with your board (in both design and assembly)
One issue in the design was that there was a jumper routed under an IC on the back of the board. An issue faced in assembly was a short between ground and power. This was fixed quickly by a lot of flux. 

#### How did you go about integrating with mechanical? What changes did you make?
I was given the dimensions of the board, and I was also told that the test points could not stick too far out. Neither of these requirements added any additional work. 

#### Other notes: what else about your board should be mentioned?

#### What errors/mistakes were made?
There were a few mistakes made. The first mistake with the design was that a jumper was placed under an IC on the bottom side. This was fixed in the most recent version on GitHub. The other mistake was a short between power and ground. This was fixed by flux and heat. 

#### If you had to do it over again, what might you change?
* If I had to do it again, I would add some test points for some of the CAN lines. The more test points, the better. I would also be more careful when soldering. Another thing I would do is check for obvious DRC rule violations like the jumper under the IC.
* For this question and the previous one, go back to the board/schematic in eagle and either change them if it can be done quickly enough, or make a note for the future

#### What did you do that was spot on?

#### Calculations

#### Links
Any addition links if relevant

#### Side Notes
- Any fun side details

#### Keywords
Search keywords.

#### Tech Report Paragraph
The Quad ESC Controller board connects the Backplane and Raspberry Pi to the Lumenier Quad ESC on the adapter board, which used to be on the Controller board. The STM microcontroller controls the PWM sent to the ESC, and communicates via the telemetry pin; it also sends ADC to the ESC. This year, there are additional test points added to make debugging the PWM signals easier.

#### Pictures
