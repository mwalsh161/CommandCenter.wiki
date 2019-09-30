# SolsTiS

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BSources/%2Bmsquared/SolsTiS.m "repo")
```
SOLSTIS Control parts of SolsTis (msquared) laser
   Talks via the hwserver (via the driver)
   All methods go through a set.method to perform operation

 Similar to the EMM, this cannot load if the EMM is loaded
 already. It will error in loading the solstis driver.

 A few notes:
   - updateStatus will set showprefs to NaN if no server
   - The range of this laser is updated upon successful connection to
       Drivers.msquared.solstis
   - The etalon lock removal resets resonator percentage/voltage and
       is not updated in this source
   - tune and WavelengthLock will try and track frequency as tuning
       (both use a pause(1) to wait for msquared to begin tuning)
   - updateStatus at the end of the set methods may be executed before
       the operation on the laser has finished (setting outdated values)
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
