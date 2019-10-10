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
- [Common Methods,  Properties, and Events](#common-methods-properties-and-events) (e.g. superclass hierarchy)
    - [Module Patterns](#module-pattern)
- [Specific Methods and Properties](#specific-methods-and-properties) (of all _types_ enumerated above)

Individual module pages are meant to be up to date with the [dev](https://github.com/mwalsh161/CommandCenter/tree/dev "repo") branch.

# Prefs
More information on the implementation of prefs classes can be found at the [Prefs Wiki](prefs "Prefs Wiki"). Here we will discuss how you declare a property as a pref.

There are three special properties that CommandCenter looks for:
- `prefs`: The set of properties that get saved between sessions (e.g. CommandCenter, MATLAB, or computer restarting). By default, these are the settings as well (if `show_prefs` isn't defined).
- `show_prefs` (soon to be `show_settings`): see [settings](#settings) for more details. For the GUI settings, this completely overrides `prefs`. It will instruct CommandCenter to display the listed properties as settings in the GUI. It can include any properties (they don't have to be prefs). It has **no** impact on what gets saved or not to persistent memory.
- `readonly` [**now obsolete**]: Instructs CommandCenter to disable the editing of these settings. Instead you should use the `readonly` property of the [class-based pref](prefs "Prefs Wiki"). 

Prefs are stored to persistent memory when the module gets destroyed.

They can be reloaded into the object by calling the `[...] = obj.loadPrefs(...)` method (see [below](#common-methods-properties-and-events) for details) of the module which is usually done in the constructor.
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
A faint white line separates default and custom module settings (black arrow).

<img src="static/CC_captures/imaging_control.png" alt="Module Control" width="250"/>

Typically:
- They are editable or readonly
- Any property that is implicitly or explicitly supported as a [pref](prefs "Prefs Wiki").
- By default they are **all** properties that are prefs. This makes sense because `prefs` are the dynamic (not hard-coded) part of a module. This set of properties is extended to include any property defined as a class-based pref.
- If `show_prefs` is defined, they are exactly that set of properties.

This is the description of the default behavior for the module's `obj.get_settings()` method. See [common methods](#common-methods-properties-and-events) for more details. However, this can obviously be overloaded if desired (although I think it is flexible enough with properties that it wouldn't make sense to do so).

# Module Singleton Behavior
The most important thing to understand is that this behavior enforces calling the constructor of a module through that module's `instance` method (see [below](#methods "Module Methods Wiki") for details).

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

# Common Methods, Properties, and Events
The superclass hierarchy is as follows:

         handle             handle
           │                  │
      Base.Singleton   Base.pref_handler
           └─────────┬───────┘
                Base.Module
                     │
                Module.[TYPE]
                     │
             [TYPE].[MODULE NAME]

[handle](https://www.mathworks.com/help/matlab/handle-classes.html "MATLAB docs")
• [Base.Singleton](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/Singleton.m "Repo Location")
• [Base.pref_handler](https://github.com/mwalsh161/CommandCenter/blob/dev/%2BBase/pref_handler.m "Repo Location")
• [Base.Module](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/Module.m "Repo Location")
• [Modules.*](https://github.com/mwalsh161/CommandCenter/tree/master/%2BModules "Repo Location")

Only methods/properties accessible by the module are discussed (public/protected).
The prefix is simply to show you where they are defined.
From the perspective of the module, these are all inherited (with an exception to constructors and destructors).

### Properties
 - `Base.Singleton.singleton_id`:
 Intended to be used by a module's `instance` method to determine if a new instance should be created.
 This is currently only useful for Driver modules since they can accept input (one class can represent more than one physical piece of equipment identified by an input parameter like IP address, for example).
 - `Base.Module.logger`:
 This provides access to a [logger](home#logger "Logger Wiki") instance.
 If CommandCenter is loaded, it will have been set by CommandCenter's opening function to be the logger the rest of CommandCenter is using ([Logger.m](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/Logger.m "Repo Location")).
 If CommandCenter is not open, it resorts to its default value of the [console logger](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/Logger_console.m "Repo Location").
 - `Base.pref_handler.pref_set_try`:
 Due to the implementation of [prefs](Prefs "Prefs Wiki"), errors when setting prefs are "downgraded" to warnings (because all of this is in a listener callback).
 Warnings do not halt execution of the program which can be problematic in some cases.
 Setting this to true will prevent the raising of the error (e.g. throwing the warnings), and the error can be retrieved in `last_pref_set_err` after attempting to set.
 - `Base.pref_handler.last_pref_set_err` (readonly): The error that occurred on the last attempted set of a pref or empty.

### Events
 - `Base.Module.update_settings`:
 When this event is triggered (by calling the [notify](https://www.mathworks.com/help/matlab/ref/handle.notify.html "MATLAB docs") method), CommandCenter performs the calls necessary to reload the settings panel (as if the module has been loaded/made active for the first time).

### Methods
 - `Base.Singleton.instance` (Abstract, Static):
 This method must be defined for _each_ module created because of how MATLAB's [mlock](https://www.mathworks.com/help/matlab/ref/mlock.html "MATLAB docs") method works.
 The purpose of this method is to store existing instances and check `singleton_id` to determine if a new instance needs to be created.
 Assuming a module called `Module`, two example `instance` method implementations are:
 ```matlab
function obj = instance(id)
    mlock;             % Keep all Objects in memory
    persistent Objects % Objects persists between function calls
    if isempty(Objects)
        Objects = Module.empty(1,0);
    end
    % Cycle through existing instances to see if they satisfy input
    for i = 1:numel(Objects)
        if isvalid(Objects(i)) && isequal(id, Objects(i).singleton_id)
            obj = Objects(i);
            return
        end
    end
    % If none of them do, create a new one and store it
    obj = Module(id);
    obj.singleton_id = id;
    Objects(end+1) = obj;
end

function obj = instance()
    mlock;            % Only to keep the only instance in memory
    persistent Object % Object persists between function calls
    if isempty(Object) || ~isvalid(Object)
        Object = Module();
    end
    obj = Object;
end
 ```
 - `Base.Singleton.Singleton` (constructor): Assert the module is written "safely" and has been properly called.
    - Ensure called from the `instance` method.
    - Ensure privileges of the module's constructor are private or protected.
    - Ensure the `instance` method locked the object in memory.
 - `Base.Singleton.delete`: This unlocks the class that should have been locked in the `instance` method.
 - `Base.Module.Module` (constructor): The module constructor does a few things behind the scenes to keep things running as one would expect.
    - Generates a namespace to save the (prefs)[#prefs].
    - Prepares the logger (to console if instantiated without the rest of CommandCenter)
    - Attaches listeners to clean up properties that have a module is their value for when that module gets deleted (see [module patterns](#module-patterns) for more explanation).
    - Cycles through all properties to re-construct any modules declared as a default. This is necessary because MATLAB only executes the default properties once (see [MATLAB help](https://www.mathworks.com/help/matlab/matlab_oop/specifying-properties.html#brqy3km-10 "MATLAB docs")).
    - Adds itself to CommandCenter's [list](home#other-relevant-methods "CommandCenter methods") of all instantiated modules.
 - `Base.Module.delete`: Cleans up the module's footprint and saves prefs.
    - Saves prefs
    - Cleans up listeners to module's destruction event for modules assigned to properties.
    - Cleans up itself from CommandCenter's [list](home#other-relevant-methods "CommandCenter methods") of instantiated modules.
 - `datastruct = Base.Module.prefs2struct([datastruct])`: Turns all properties that are [prefs](#prefs) into fields of a struct. If a struct is given as input, instead of starting with a new struct, these properties are appended as fields in the given struct.
 - `[warnings] = Base.Module.loadPrefs(['include'|'-exclude'])`: With no inputs or outputs requested, this will load all prefs into the object's properties.
All errors during this process are thrown as warnings.
If an output variable is requested, the errors are _instead_ returned in a struct. Their corresponding field is the name of the pref in which the error occurred.
If inputs are specified as property names, only those will be the ones that are loaded.
If these inputs have a '-' prefix, those properties will be excluded (e.g. `obj.loadPrefs('-pref1','-pref2');` will exclude `obj.pref1` and `obj.pref2` from being loaded; whereas `obj.loadPrefs('pref1','pref2');` will result in only `obj.pref1` and `obj.pref2` being loaded).
 - `tasks = Base.Module.inactive()`: This method is called by the manager when the [inactivity timer](home#inactivity-monitor) has triggered.
It should take the appropriate action and return a char array describing to the user what action took place.
 - `settings = Base.Module.get_settings()`: This is called by the default `Base.Module.settings` to retrieve the name of properties to be treated as settings.
The default behavior is described in [settings](#settings).
 - `Base.Module.settings(panelH, pad, margin)`: The method responsible for building the module's custom settings.
The inputs are the handle to the panel to place everything, the padding in pixels that should be used between settings and the margin specified as a 1x2 ([left, right]) double.
This should iterate through the sequence of calls outlined in [Prefs](prefs "Prefs Wiki") to build the UI.
It can retrieve a property's pref class by calling `mp = obj.get_meta_pref('pref1');`.
- `Base.pref_handler.pref_handler` (constructor):
Assigns any callbacks declared in class-based prefs (e.g. their `set` methods) and attaches [Post/Pre Set/Get listeners](https://www.mathworks.com/help/matlab/matlab_oop/listening-for-changes-to-property-values.html "MATLAB docs") to all of these prefs.
- `el = Base.pref_handler.addlistener(...)`:
Overloaded version of [handle.addlistener](https://www.mathworks.com/help/matlab/ref/handle.addlistener.html "MATLAB docs").
If called in a way that would have normally returned an [event.proplistener](https://www.mathworks.com/help/matlab/ref/event.proplistener.html "MATLAB docs"), instead it returns a [Base.preflistener](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/preflistener.m "Repo Location") (intended to be a drop-in replacement).
- `prefs = Base.pref_handler.get_class_based_prefs()`:
Returns a cell array of character arrays representing the name of all properties defined as class-based prefs.
- `val = Base.pref_handler.get_meta_pref('name')`:
Given the name of a _property_ (does not have to be defined as a class-based pref or a pref at all), return the governing class-based pref object.
If it is not explicitly defined as a class-based pref, this method will inspect the default type and the current value to choose the appropriate class-based version and return an instance with default values.
In the implicit case, `pref.auto_generated` will be set to `true`.


## Module Pattern
This section is intended to cover a few additional patterns that are defined in `Base.Module` (not including the inherited [singleton patterns](#module-singleton-behavior "singleton behavior")).

### Module as Properties (and garbage collecting)
Suppose module `A` sets one of its property's default value to module `B`.
As mentioned above, MATLAB only evaluates default properties once ([MATLAB help](https://www.mathworks.com/help/matlab/matlab_oop/specifying-properties.html#brqy3km-10 "MATLAB docs")), so module `A`'s constructor will re-instantiate module `B` if necessary.
Regardless, module `A` will "re-set" that property to itself to trigger the listener described next.

The part not covered here is what happens when module `B` is deleted while it is currently assigned to a property in module `A`.
If the default value of the property in module `A` was anything related to a module (e.g. `B` itself, or `Base.Module.empty()` or `Modules.Imaging.empty()`) the constructor of `A` assigns a [PostSet listener](https://www.mathworks.com/help/matlab/matlab_oop/listening-for-changes-to-property-values.html "MATLAB docs") to that property (hence why in the case of the default value being `B`, it gets "re-set" after this listener is created).

The `PostSet` listener then attaches another event listener on the `ObjectBeingDestroyed` event of the module being assigned to the property (module `B` in the above example).
The callback to this event simply sets the original property that used to point to `B` to an empty array (`[]`).
For example:
```matlab
module_A = A.instance(); % In the classdef, this has "prop = Base.Module.empty();"
module_B = B.instance();
module_A.prop = module_B;
% This triggers module_A to attach a listener to module_B's ObjectBeingDestroyed event
fprintf('%s\n', class(module_A.prop));
delete(module_B); % This triggers module_B's notification of its ObjectBeingDestroyed event
% This causes module_A to garbage collect its "prop" property
fprintf('%s\n', class(module_A.prop));
```
would result in the following output:
```matlab
B      % The value being a handle to module_B (the instance of class B)
double % The value being []
```

If this is loaded and an [active_module](Managers#shared-properties "Manager Properties") in CommandCenter, this will automatically update the GUI showing that `B` has been dereferenced (due to being deleted).
This is all done from [Manager](Managers "Managers Wiki") PostSet listeners.

### preflisteners
The way class-based prefs work is to basically monopolize the Pre/Post Set/Get listeners such that the "meta" pref (e.g. the class-based pref instance) can be swapped out when the user tries to set or get the associated property. I will refer to these particular listeners as the "proplisteners".
Because of this, and MATLAB's [limitations on listeners](https://www.mathworks.com/help/matlab/matlab_oop/events-and-listeners-concepts.html#bu6ly99 "MATLAB docs") (namely the unspecified order they are executed) requires a novel approach.

This is solved by implementing `pref_handler`'s own concept of Pre/Post Set/Get listeners (referred to as "preflisteners") that are virtually (I should say, intended to be exactly) identical to MATLAB's implementation.
Unfortunately MATLAB's eventlistener objects are all [Sealed](https://www.mathworks.com/help/matlab/matlab_oop/class-attributes.html "MATLAB docs"), so instead everything is attempted to be re-created in [Base.preflistener](https://github.com/mwalsh161/CommandCenter/blob/master/%2BBase/preflistener.m "Repo Location").

The enabled _preflisteners_ get executed (in the order they are created) in the appropriate Pre/Post Set/Get _proplistener's_ callback that has already been setup for the original property in question.

# Specific Methods and Properties
Each type of module may define further abstract components or implement opt-in methods/properties.
A general pattern for opt-in methods is to define it in the superclass with a warning indicating the subclass should overload it.
Once properly overloaded, the warning definition of the method will never get called, and the subclass definition will.

## Databases
### Properties
**Make sure links to the general ["properties"](Modules#properties) still work as intended!**

### Methods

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