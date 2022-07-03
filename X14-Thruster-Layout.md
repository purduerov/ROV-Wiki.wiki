# Thruster Layout + Vehicle Architecture + Stability


|  |  PART Summary |
| ------------- | ------------- |
| Vehicle  | X14 ROV _Sub-Optimal_ |
| Contributors | Peter, Jon |

[SID Link]()  
[REPO Link]()

#### Tech Report ParagraphThe layout of the thrusters is a critical design decision that drives vehicle architecture and defines maneuverability, the primary function of the ROV. 

Common industrial ROVs fall into two broad categories. First, there are massive vehicles equipped for underwater maintenance using complex multi-jointed robot arms. The second type of ROV is typically a small agile vehicle, primarily using sensors. 
Typically, our team has built robots more reminiscent of the first type of ROVs. These can be broken down into the basic concepts about stability. 

Buoyancy
The goal of ROV design has been to build a vehicle that is neutrally buoyant, meaning that the displaced mass exactly equals the mass of the ROV, resulting in no buoyant force. This means the ROV never has to do work to hold depth. This is modeled in CAD, but we design in the ability to manipulate this by adding small pieces of foam or ballast mass for fine tuning. 

Stability
The second key element is stability. Our team has also historically placed an emphasis on building a stable ROV, meaning that the center of mass is below the center of buoyancy. This makes the dynamics in the pitch and roll planes, the same as that of a damped pendulum. The ROV returns to its upright orientation. An unstable ROV will have its buoyancy torque acting to invert the ROV, which is of course undesirable. However, there is also a neutral point for stability, where the center of mass and center of buoyancy are colocated. This condition is called marginal stability. Just as neutral buoyancy eliminates the need for work to hold vehicle depth, marginal stability eliminates the need for work to hold orientation. Due to uncertainty in mass exact position of CoM and CoB, we targeted a very small stability. 

The simple description of stability from CoM and CoB is very useful and simple to understand, but only applies to the static case, when the ROV is not moving. When the vehicle starts moving, dynamic stability is governed by the positions of the CoM, the CoB (although this matters less with a vehicle that is nearly marginally stable), the effective point of thrust application, and the effective point of drag. In motion, the various forces all create a torque about the vehicle’s center of mass. The buoyant (hydrostatic) force is orientation dependent, the drag (hydrodynamic) force is velocity dependent, and the applied thruster force is user controlled. When these torques act in a way that allows the vehicle to continue in the commanded direction, the vehicle is dynamically stable. When the torques do not balance out and keep the vehicle on course, control effort must be exerted to compensate, claiming limited power resources and reducing overall vehicle performance. 

To address these issues, we developed a unique thruster configuration and vehicle layout with the goals of neutral buoyancy, marginally static stability and positive forward dynamic stability. This resulted in a very symmetric vehicle to colocate effective thrust point, effective drag point, and CoM. Symmetry breaking is required to provide control effort in all three principle moments. The thrusters are also biased to maximize forward thrust as pitch and yaw moment. This configuration also allows for effective lateral translation (strafe) at the expense of vertical thrust and roll moment. 

These characteristics take the important features of industrial tool-using ROVs (ability to move in the plane effectively: forward, strafe, and yaw) and small “torpedo-like” ROVs (dynamic stability). Our previous ROVs achieved surfacing by allocating four thruster to vertical movement (which also provide pitch and roll control) at the expense of greater forward and lateral thrust. Our old ROVs also focused on static stability and neglected dynamic stability concerns. Sub-Optimal achieves agility in dynamic operations and surfaces quickly by reorienting the forward direction of the vehicle toward the edge of the pool. This takes advantage of the most power, least drag, and passive dynamic stability. 

Optimized thruster angle selection was enabled by use of a simulation tool developed in MatLab that plots the maximum simultaneous thrust and moment envelopes of the vehicle. 

X13 _Triton_
![](https://github.com/purduerov/ROV-Wiki/blob/master/Media%20Gallery/X14_Sub-Optimal/Triton%20Force%20and%20Moment%20Envelopes.png)
X14 _Sub-Optimal_
![](https://github.com/purduerov/ROV-Wiki/blob/master/Media%20Gallery/X14_Sub-Optimal/Sub-Optimal%20Force%20and%20Moment%20Envelopes.png)
X13 _Triton_
![](https://github.com/purduerov/ROV-Wiki/blob/master/Media%20Gallery/X14_Sub-Optimal/Triton%20Dynamic%20Stability.png)
X14 _Sub-Optimal_
![](https://github.com/purduerov/ROV-Wiki/blob/master/Media%20Gallery/X14_Sub-Optimal/Sub-Optimal%20Dynamic%20Stability.png)

Qualitative Stability Analysis
* X13 is strongly statically stable and has additive dynamically destabilizing moments. 
* X14 approaches marginal stability and has drastically reduced moment arms for dynamic destabilizing forces. 

The hydrodynamic drag force is difficult to model and is velocity dependent. A major area to improve on is the accuracy of our modeling of dynamic behavior. 






