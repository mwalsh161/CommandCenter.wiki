# Open

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BExperiments/%2BSlowScan/%40Open/Open.m "repo")
```
Open Open-loop laser sweep for slowscan
 Set center freq_THz
 Sweeps over percents (usually corresponding to a piezo in a resonator)
   - If tune_coarse = true, first moves laser to that frequency;
   otherwise scan is perfomed wherever the laser is
   - If center_scan = true, percents are relative to wherever the
   initial percentage is prior to starting sweep. This can be quite
   useful in combination with tune_coarse for lasers that don't leave
   the percent centered at 50 after tuning.

 NOTE: plotting averages over average loop, which might not be same
 frequencies, or even close if laser mode hops. All averages are saved.
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
