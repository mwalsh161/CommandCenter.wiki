# super_invisible

Last updated: September 30, 2019 (16:58 EST)

[Link to code on branch `dev`](https://github.com/mwalsh161/CommandCenter/blob/dev/Modules/%2BExperiments/%2BSmartSample/super_invisible.m "repo")
```
SmartExperiment Takes care of settings for SmartSample and navigation
   Notice, this is not an experiment, so inherit this as well as
   Modules.Experiment

   After a run is complete, SmartSample is not erased (by default) -
   user can overload GetData to erase it if desired.
   Data axes (the sample map) are assigned a click callback to make
   for easy navigation across sample.

   On Init:
       Make sure to assign obj.wl and obj.gl (used in SmartSample init)
       DONT delete prefs! You can add to them in your constructor:
           obj.prefs = [obj.prefs,{'new_pref1','new_pref2',...}]

  Methods that can be overloaded:
       function map = modifyMap(obj, map)
           This is called after map consturction in obj.run, but
           before navigations loop begins.
       function pre_run(obj,statusH,managers,ax)
           Executed after run has prepared its plots and everything.
           It creates 3 axes, and all obj.navitagion data should be
           initialized by this functions executions.
       function post_run(obj,statusH,managers,ax)
           Last thing executed in run method (turn off equipment etc).
           Executed even if error/abort occurs somewhere.
       function data = GetData(obj,stage,imager) [CC calls directly]
           You know the drill
       function todo(obj,statusH,managers,ax,currentPos)
           Function executed at each position on sample after
           autofocus (best to use custom data property)
           NOTE: errors on this fn are not logged. User can make
           custom try/catch statements in this fn.
               The run method will

   Custom Settings (note this is not protected from abuse):
       function  settings(obj,panelH,~,~)
           settings@Experiments.SmartExperiment_invisible(obj,panelH)
           controls = allchild(panelH);
           positions = reshape([controls.Position],4,[]);
           offset = max(positions(2,:));
           spacing = 1.5;
           line = 1;
```
## Methods
- Coming Soon!

## Properties
- Coming Soon!
