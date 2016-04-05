# uSS Base class and Updater

uSS uses another base class on top of MonoBehaviour - USTDBase
This class allows uSS to use USSUpdater component.

The USSUpdater(or Updater) **cuts the amount of Unity messaging void Update() calls** to 1 per set of USTD components.

Test show that Unity native Update() is at least 5x times slower than direct method or delegate call.
With USSUpdater this problem is solved using caching.

Once you add a uSS component to an object, on launch it will automatically attach an USSUpdater to
gameobject it is sitting on. Then it will subscribe itself to Updater's stdUpdate event.

The USTDBase derived objects dont implement Unity Update(), they use **override stdUpdate()** .

**So no matter how much components are attached to one GO, while they are derived from USTDBase they are collectively receiving JUST ONE update call per whole stack, effectively allowing you to have big amount of small focused components with low performance overhead.**

Please look at implementation of [[PositionConstraint]] for example.


