# umanager_invisible

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BImaging/%2Bumanager/%40umanager_invisible/umanager_invisible.m "repo")
```
UMANAGER_INVISIBLE Provides interface to micromanager with basic
camera control.

 Subclasses should inherit this and define the Abstract properties. Anytime
 one of these properties changes, the subclass should call the init method.
 NOTE: the init method should also be called in the constructor; it is not
   called automatically here in case the subclass doesn't have the abstract
   properties set yet.

 The core of micromanager should be accessed through the Sealed "mmc" method
   varargout = obj.mmc(function_name, arg1, arg2, ...)
   NOTE: varargout is based on how many outputs the caller requested, not the
         number returned by obj.core.(function_name)

 TODO: Dynamically fetch devices capable settings
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
