# VelocityLaser

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BSources/%40VelocityLaser/VelocityLaser.m "repo")
```
VelocityLaser used to control all aspects of the tunable laser.

   Loads instances of serial connection and wavemeter. Used for
   course and fine tuning/scanning of laser.

   The on/off state of laser is controlled by the PulseBlaster (loaded
   in set.ip).  Note this state can switch to unknown if another
   module takes over the PulseBlaster program.

   Power to the laser can be controlled through the serial object
   - obj.serial.on()/off() - however, time consuming calls!

   The laser tuning is controlled by the methods required by the
   TunableLaser_invisible superclass. In particular, the TuneCoarse
   method of this source class is recommended over directly calling
   the driver class equivalent (set.Wavelength), as the source method
   uses a calibration function to improve the accuracy of wavelength
   setting
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
