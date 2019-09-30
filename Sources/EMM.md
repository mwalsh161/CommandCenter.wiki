# EMM

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BSources/%2Bmsquared/EMM.m "repo")
```
EMM Mainly to implement coarse tuning and solstis resonator tuning.
 Similar to the SolsTiS, this cannot load if the SolsTiS is loaded
 already. It will error in loading the solstis driver.

 Do not trust any reported values! Always update status if you want to read a value.

 When setting hwserver_ip, it is important that this class loads the
 solstis driver before the EMM in case it is in use and needs to
 report an error instead of loading.

 EMM takes control of solstis by updating wavemeter channel. As such,
 the solstis wavelength query is used here too.

 NOTE: might be a way to inherit Sources.msquared.SolsTiS and cut way
 back on redundant code. Would need to consider how to overload
 setmethods in this subclass and consider where prefs get loaded
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
