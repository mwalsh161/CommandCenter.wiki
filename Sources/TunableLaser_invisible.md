# TunableLaser_invisible

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BSources/TunableLaser_invisible.m "repo")
```
TUNABLELASER_INVISIBLE Superclass for all lasers that can have their
frequency tuned.
Properties:
   tuning: flag indicating laser is still tuning (should be updated on
       getFrequency calls)
   setpoint: frequency in THz where the laser was last told to be set
   locked: true if laser is in a closed-loop state, false otherwise
   range: the tunable range of the laser in THz
Methods:
   TuneCoarse: Tune coarse tuning method to a unit-value
   TunePercent: Tune percentage (0,100) of presumed fine-tuning
   TuneSetpoint: Tuning with feedback to a unit-value
   getFrequency: Should return a real-time readout of laser frequency (NOT just setpoint, but where the laser ACTUALLY is)
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
