# stage

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BDrivers/%2BNIDAQ/stage.m "repo")
```
GALVOS Control Galvo position and perform scans (3 dimensions)
   4 Lines are necessary to perform scans
       digital APD input  - collects n+1 samples to display the difference of them (making it n samples)
       Analog Output for a galvo - outputs n samples then resets voltage to what it was before starting.
       Analog Output for the other galvo
       Digital Output for th external sync line - outputs n+1 periods

   Triggering occurs on the rising edge.
   Data is stored in the nidaq until StreamToImage is called.  This
   function also cleans up tasks. One downside of this is resources on
   the nidaq aren't free until data is read and tasks cleaned up.

   Error handling is left to nidaq.
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
