# solstis

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BDrivers/%2Bmsquared/solstis.m "repo")
```
SOLSTIS Instantiates hwserver for the msquared solstis laser

 This driver will only ALLOW a SINGLE instantiation. This is to
 protect the SolsTis from getting stuck in an EMM state, since only
 the EMM knows how to recover from that.

 When setting target wavelength, the command does not block. The
 command may also fail to perform any tuning operation, and the user
 should be responsible to check the lock/tuning status using the
 getWavelength method.

 The resonator and etalon tuner methods will error if used when the
 laser is locked.

 Also note, setting locks usually return before lock is registered on
 web-interface. There is a chance that the lock is not applied
 immediately after setting. Best to check status if needed.
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
