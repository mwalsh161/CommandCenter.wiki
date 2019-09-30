# dev

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BDrivers/%2BNIDAQ/%40dev/dev.m "repo")
```
Matlab Object Class implementing control for National Instruments
 Digital Acquistion Card. Only voltage implemented, no current.

 Primary purpose of this is to create tasks and lines and manage the
 GUI.  Other task based control is in Drivers.NIDAQ.task

 Singleton based on DeviceChannel

 All task control is in the task object returned by dev.

 Typical Work Flow for reading
                 0. Initialize lines*
    1. Create a task          1. Quick Read/Write
    2. Configure task
        b. Add Lines
        a. Configure Timing
    4. Start Task
    5. Clean up
 *Only needs to be done once

 obj.view starts the GUI to help manage lines. Clearing the obj will
 not delete it while the GUI exists. Use delete(obj) to be sure.

 Note that the counter uses implicit timing, so it requires a separate
 pulse train task (task that has ConfigurePulseTrainOut called with
 it).  This allows multiple things to be synced to the pulse train.

 One instance controls 1 physical device. Multiple instances can exist
 simultaneously for different hardware channels. If you need two
 devices to work together, a new class should be designed.

 Depending on how the C libraries are written, this could produce
 many warnings because loadlibrary does not recognize '...' in the
 header file. Edit the prototype file (not header file) and use it
 instead to fix these warnings. Eliminating unused functions will
 decrease load time.

 To see what function from the dll are loaded - look through the
 nidaqmxprototype.m
 If you wish to add functions - search through the
 full_list_functions.m and copy them to nidaqmxprototype.m

 Inspired from code by: Jonathan Hodges, jhodges@mit.edu, (2009)
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
