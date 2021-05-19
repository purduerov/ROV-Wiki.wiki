## Bad Assumptions to Make While Designing Something
##### And the correct mindset to have in response to them.

### General
* This was done last year, so it's correct. 
    - _Mistakes are made and not always corrected. Don't assume that because something was done
    last year that it is correct._
* I can change this because there is no reason it's this way. 
    - _Flipping to the otherside of the previous assumption. There are reasons many things are done.
    If there is a part of a design you want to change, make sure you're not worsening the design._
* My (mechanical/electrical/software) issue can be fixed by (mechanical/electrical/software).
    - _Other technical teams usually can't compensate for another technical team's issues. Make
    sure things work._
* I don't need to prototype my design.
    - _If you're making a new design, prototype it to show it works how you think. Changing
    to a new design and not prototyping it is a ripe way to cause delays and integration issues._
* I don't need to test this new part.
    - _If you are using a new part, order it early and test it. This could be something
     like a new ESC or Solenoid that functions differently than one might think._

### Mechanical
* My tool works because it works in air.
    - _Tools behave very differently in water. Water dampens movement and changes buoyancy. And
    piloting and using it on the ROV is another matter._
* My tool works because it worked once.
    - _For a tool to work well, it should work a vast majority of the time, be easy to use on
    the ROV, be resilient to breaking, and more._
* My tool works because I can operate it with my hand.
    - _It's easy for something to work when you hold it and actuate it by hand. Put it on the
    end of a 10 foot PVC pole to get a bit of a feel for using it on the ROV._
* There will be an easy camera view of my tool.
    - _There are a limited number of cameras and angles we can have on the ROV. Check the views
    in CAD and make sure you can see your tool and that it's usable._
* I don't need to model this.
    - _Not modeling boards, connectors, props, etc is a great way to produce a design that doesn't
    integrate well. Made sure you've covered your bases with models._
* I do need to model this.
    - _It is possible to go overboard and model to much. The main disadvantage is to making
    something with too tight of tolerance, something overly complex, or just a big assembly to open._
* Wires have 0 bend radius.
    - _Wires bend. This can't be neglected or electronics won't fix_
* I don't need to model the internals of my enclosure.
    - _The PCBs, connectors, large components, and some wires need to be modeled in an enclosure
    to ensure the design is viable._
* Boards are 2D.
    - _Standard 2 layer PCBs are 0.063 in thick or about 1.6mm. Then add components heights on and
    you get something that can't be assumed to be 2D._
* Nothing will ever leak.
    - _Enclosures do leak on occassion._
* My enclosure will only ever be sealed once.
    - _Part of the challenge of an enclosure is that it will be sealed and unsealed often.
    This can be an issue for things like flat gaskets that can only be cycled a few times.
    Unsealing the enclosure needs to be considered and designed to be relatively easy and quick._
* My tool/enclosure can be used without a mount.
    - _Things must mount to the ROV. Don't forget it, or it won't be used._
* I won't need to unmount my tool/enclosure.
    - _Things need to be unmounted for a variety of reasons, so don't make it too
    complicated, difficult, or permanent to unmount._
* The correct screwdriver will always be nearby for working on tool/enclosure.
    - _The team uses a lot of 6-32 screws which use a 7/64 Allen Key. Pick something standard
    and avoid using making types of screws in a design. If you can, go for a design that doesn't
    require a screwdriver._
* No design work is needed for a lid.
    - _Lids need to be designed, modeled, and produced. Don't forget them._
* Machining/3D printing will be perfect and I don't need to have tolerances or allowances.
    - _There is error in any method and part which needs to be accounted for in order for
    it to be assembled._
* Machining/3D printing can produce any geometry.
    - _Machining/3D printing cannot produce any geometry so make something conducive to
    and feasible for those methods._

### Electrical
* Power will never fail.
    - _Under some circumstances, the power to a board will fail._
* My board will not need to be tested.
    - _Every board needs to be tested, so include header pins or banana connector holes
    to power your board, points to test signals, and labels on connectors._
* My board will only be used in conjunction with the rest of the system.
    - _Same as above, your board may be used in isolation. Think about what you can do
    to make it simple to test on its own._
* The entire rest of the system will always be present and functioning.
    - _Sometimes another board isn't ready or isn't functioning. The best designs
    keep working when another isn't. Plan for backups, like putting adding extra power
    connectors, CAN bus breakouts, or a spot to terminate it (these are just past examples,
    doing these will not necessarily make **your** board better)._
* Header pins are the only connectors I need.
    - _Good connectors elevate a design. Think about them and pick something fitting.
    Header pins can be a low effort solution in a design that make assembly more effort.
    Good connectors should be keyed, support lots of mating and unmating cycles, and be
    quick and reliable to make (for board to wire)._
* I will always remember exactly what traces and pins are what on my board.
    - _Put labels on your board so you know what's what._
* I will be the only one to ever use my board.
    - _Other people will use your board, so try to make things sensible/standard and use labels._
* My board will only ever be used in the current stack.
    - _Your board may be used in a future or even previous stack, so adding "contingencies"
    is a huge win for it being used in a pinch._
* People will know exactly where and how to plug my board in.
    - _Key your connectors and puts labels on them._
* These connectors will be easy to make.
    - _Connectors may require a special crimp or applicator. Check that we have them first._
* These connectors exist.
    - _Check the connector you are using exists and order it once you are reasonably confident
    you will use it. This sounds dumb, but it **has** happened in the past._
* My board is accessible.
    - _Your board may be at the bottom of a stack in a difficult to seal enclosure that
    is difficult to access. Don't think that it can be accessed at any time._
* The boards will only ever be installed once.
    - _Boards are put in place and taken out many times._
* If boards work in isolation, the ROV works.
    - _There's a lot more to the ROV working than one PCB working._
* If the boards work together, the ROV works.
    - _There's a lot more to the ROV working than all the PCBs working. Wire connectors
    and thrusters need to be made, etc._
* Passives have 0% tolerance.
    - _All parts varying a bit from their specified value. When necessary, search for something
    with low tolerance (1%) or add extra parts to get a better tolerance._
* There exists a component at exactly the value and size I need.
    - _Certain components will only come in a larger size package. Check that what you're using
    is actually feasible._
* Nothing produces heat.
    - _Many components might produce heat that could introduce problems._
* Noise won't be a problem.
    - _Noise (and related issues) can cause errors that are hard to find,
    and even more so when they're intermittent. Don't disregard it when designing._
* Noise will be a problem.
    - _Noise is not necessarily a reason to chicken out of a design. Be sure to
    thoroughly test it. Many issues in the past have been chalked up to noise that
    aren't actually noise issues._
* Once we get in the water, we can qualify immediately.
    - _There is a lot of pilot practice and learning that goes into qualifying. And some things
    are only learned while in the water (though you should do your best to avoid learning them late)._
