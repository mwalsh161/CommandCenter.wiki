This page will discuss what a module is, how it is constructed and important concepts.

It will also outline the necessary components for each _type_ of module (abstractly defined in [+Modules/](https://github.com/mwalsh161/CommandCenter/tree/master/%2BModules "repo") of the repo with their implementations stored in the [Modules/+*](https://github.com/mwalsh161/CommandCenter/tree/master/Modules "repo")):
- [Databases](#databases)
- [Experiments](#experiments)
- [Imaging](#imaging)
- [Sources](#sources)
- [Stages](#stages)
- [Drivers](#drivers)

## Contents
- [Prefs](#prefs)
- [Settings](#settings)
- [Module Singleton Behavior](#module-singleton-behavior)
- [Common Methods and Properties](#common-methods-and-properties) (e.g. superclass hierarchy)
- [Specific Methods and Properties](#specific-methods-and-properties) (of all _types_ enumerated above)

Individual module pages are meant to be up to date with the [dev](https://github.com/mwalsh161/CommandCenter/tree/dev "repo") branch.

# Prefs
More information on the implementation of prefs classes can be found at the [Prefs Wiki](prefs "Prefs Wiki"). Here we will discuss how you declare a property as a pref.

There are three special properties that CommandCenter looks for:
- `prefs`: The set of properties that get saved between sessions (e.g. CommandCenter, MATLAB, or computer restarting). By default, these are the settings as well (if `show_prefs` isn't defined).
- `show_prefs` (soon to be `show_settings`): see [settings](#settings) for more details. For the GUI settings, this completely overrides `prefs`. It will instruct CommandCenter to display the listed properties as settings in the GUI. It can include any properties (they don't have to be prefs). It has **no** impact on what gets saved or not to persistent memory.
- `readonly` [**now obsolete**]: Instructs CommandCenter to disable the editing of these settings. Instead you should use the `readonly` property of the [class-based pref](prefs "Prefs Wiki"). 

Prefs are stored to persistent memory when the module gets destroyed.

They can be reloaded into the object by calling the `[...] = obj.loadPrefs(...)` method (see [below](#common-methods-and-properties) for details) of the module which is usually done in the constructor.
For example, a class that has the following properties blocks would be defining two prefs: "my_explicit_double" and "my_implicit_double" (see [prefs](prefs "Prefs Wiki") as to why `SetObservable` and `GetObservable` flags are set):
```matlab
properties(SetObservable,GetObservable)
    my_explicit_double = Prefs.Double(5,'min',0,'max',13);
    my_implicit_double = 3;
end
properties
    prefs = {'my_explicit_double','my_implicit_double'};
end
```

To make sure these get loaded back to the object upon instantiation, the constructor may look something like this (see [module singleton behavior](#module-singleton-behavior) as to why `Access=private` for constructors):
```matlab
methods(Access=private)
    function obj = my_module()
        obj.loadPrefs();
    end
end
```

To finish an example of what behavior this will result in, imagine the following block of code (specific call syntax is explained in [module singleton behavior](#module-singleton-behavior)):
```matlab
mod = my_module.singleton();
fprintf('%i, %i\n',mod.my_explicit_double, mod.my_implicit_double);
mod.my_explicit_double = 10;
mod.my_implicit_double = -2301;
delete(mod); clear('mod'); % Even close MATLAB

mod = my_module.singleton();
fprintf('%i, %i\n',mod.my_explicit_double, mod.my_implicit_double);
```
This would produce the following output:
```matlab
>> 5, 3
>> 10, -2301
```

The data types that can be saved are generally the fundamental [MATLAB data types](https://www.mathworks.com/help/matlab/matlab_prog/fundamental-matlab-classes.html "MATLAB docs").
There are a few exceptions such as other modules (again, see the [prefs page](prefs "Prefs Wiki")).

# Settings
Settings are the set of properties that a module would like to be displayed to the user in the GUI.
They appear under the default settings for that _type_ of module in that module's panel.
In the below image, the first setting defined by the "Camera" module is "binning".
A faint white line separates default and custom module settings.

<img src="static/CC_captures/imaging_control.png" alt="Module Packages" width="250"/>

Typically:
- They are editable or readonly
- Any property that is implicitly or explicitly supported as a [pref](prefs "Prefs Wiki").
- By default they are **all** properties that are prefs. This makes sense because `prefs` are the dynamic (not hardcoded) part of a module. This set of properties is extended to include any property defined as a class-based pref.
- If `show_prefs` is defined, they are exactly that set of properties.

This is the description of the default behavior for the module's `obj.get_settings()` method. See [common methods](#common-methods-and-properties) for more details. However, this can obviously be overloaded if desired (although I think it is flexible enough with properties that it wouldn't make sense to do so).

# Module Singleton Behavior
The [singleton](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/Singleton.m "Repo Location") class is the first class inherited by any module.
It has a fairly straightforward job: ensure that instances that belong to the "same" physical entity will only generate a single instance.
This is important to avoid a situation where two instances are attempting to represent the state of a single piece of hardware.
This could result in one of the instances updating it, and the other not knowing, resulting in the other having an outdated picture of the world.
For example (assuming the laser starts off):
```matlab
my_laser = Sources.my_laser.instance();
my_laser2 = Sources.my_laser.instance();
fprintf('Source On: %i, %i\n', my_laser.source_on, my_laser2.source_on);
my_laser.on;
fprintf('Source On: %i, %i\n', my_laser.source_on, my_laser2.source_on);
```
The singleton class will make the following output:
```matlab
>> Source On: 0, 0
>> Source On: 1, 1
```
whereas a non-singleton implementation would result in two separate instances:
```matlab
>> Source On: 0, 0
>> Source On: 1, 0  % my_laser2 is wrong!
```

# Common Methods and Properties
Coming Soon

# Specific  Methods and Properties
Coming Soon

## Databases
Coming Soon

## Experiments
Coming Soon

## Imaging
Coming Soon

## Sources
Coming Soon

## Stages
Coming Soon

## Drivers
Coming Soon