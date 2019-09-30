# StaticLines

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BDrivers/%2BPulseBlaster/StaticLines.m "repo")
```
STATICLINES Control all chanels of pulseblaster
   StaticLines(host_ip); % Default interactive = true
   StaticLines(__,interactive)

   Creates a continuous loop with the correct channel values.
   Does not use a stop command, so it is clear when something else
   tries to take over.

   Set the lines(index) of the line you want to 0 for off and 1 for
   on.

   If interactive is true, will prompt user to reset another client's
   connection if needed
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
