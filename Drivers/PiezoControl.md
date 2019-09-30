# PiezoControl

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BDrivers/PiezoControl.m "repo")
```
PIEZOCONTROL Use to control MDT693B piezo controller (Thorlabs)
   Uses serial connection to change the voltage on 3 piezos (x,y,z).
   The controller is not closed loop, and has an error between set
   voltage and actual voltage displayed.

   Would need to use NIDAQ to make a scan function (serial is too
   slow)

   Voltage queries all axis, so takes ~3 times as long as quering the
   axis of interest (i.e. getVX). This goes for setting too. If you
   want to set all of them at once, use setVAll

	Singleton based off COM port (see <a href="matlab:doc('PiezoControl.instance')">PIEZOCONTROL.instance</a>)
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
