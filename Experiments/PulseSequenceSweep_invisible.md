# PulseSequenceSweep_invisible

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BExperiments/%2BPulseSequenceSweep/%40PulseSequenceSweep_invisible/PulseSequenceSweep_invisible.m "repo")
```
PulseSequenceSweep Superclass to streamline running a pulse sequence
many times with a sweep between each set of samples. All averaged data
is saved for each nCounterBins (samples are immediately processed to mean and std)
 Subclasses are responsible to provide:
   ps = BuildPulseSequence(index1,index2,...)
       number of indices determined by vars
       superclass will take care of setting "ps.repeat = obj.samples" to
       assure it gets done properly.
       Returning the logical false value will be interpretted as
       skipping that point in the sequence (leaving a NaN in the data)
 And optionally:
   PreRun(status,managers,ax) -> Useful to make plot and store handle
       locally (this is called after obj.data.sumCounts and stdCounts
       are intialized to NaN
   UpdateRun(status,managers,ax,current_average,index1,index2,...) -> Useful
       to update plot data
   PostRun(status,managers,ax) -> Turn locally created equipment off, clean up, etc.
 NOTE to extend set of prefs, subclasses must extend in constructor.
   DO NOT overload the prefs property

 The superclass will require a NIDAQ.dev and PulseBlaster.Remote

 obj.data looks like: max(indices) is 1xlength(vars)
   obj.data.sumCounts = NaN([max(indices),obj.nCounterBins,obj.averages]);
   obj.data.stdCounts = NaN([max(indices),obj.nCounterBins,obj.averages]);
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
