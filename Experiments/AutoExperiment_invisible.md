# AutoExperiment_invisible

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BExperiments/%2BAutoExperiment/%40AutoExperiment_invisible/AutoExperiment_invisible.m "repo")
```
AutoExperiment_invisible is the superclass for looping through experiments
 across many emitters.

 Subclasses need to create the abstract patch_functions property and
 assign the "experiments" property in the constructor. The
 AcquireSites abstract method must also be created. Subclasses may
 find it useful to take advantage of some static helper methods
 defined here as well.

 It is safe for subclasses to add any meta data to obj.meta. This
 property is programmed to be immutable to subclasses. This can be
 done in pre/post/patch functions (or anything with access to obj).
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
