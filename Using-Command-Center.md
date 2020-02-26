A shorter intro of this can be found in the repo's [readme](https://github.com/mwalsh161/CommandCenter/blob/master/README.md "CommandCenter README.md").

## Contents
- [Menus](#menus)
    - [File Menu](#file-menu)
    - [Module Menus](#module-menus)
    - [Path Menu](#path-menu)
- [Manager Settings](#manager-settings)
- [Module Selection](#module-selection)
- [Module Control](#module-control)
    - [Stages](#stages)
    - [Imaging](#imaging)
    - [Sources](#sources)
    - [Experiment](#experiment)
    - [Save Settings](#save-settings)
- [Beyond the CommandCenter GUI](#beyond-the-commandcenter-gui)

# Menus
## File Menu
- **Load Image in CC:** This will take a file that has been saved by either `Databases.AutoSave`, `Databases.Manual`, or an equivalent module that saves data to the filesystem without modification and load the raw data back into CommandCenter's image panel.
- **Open Image in New Window:** Identical to the previous option, however instead of loading in CommandCenter's image panel, it will open a new [_Smart Image_](smart-image "Smart Image Wiki") window.
- **Camera Calibration:** If there is an active imaging module loaded, this will be enabled. It will go through a process of taking images and asking the user to draw lines between features and specifying their size. Using these lines, a calibration value will be generated. Special action is taken when the imaging device is the same as the stage (e.g. the case of galvos). See [Imaging modules](modules#imaging-manager "Imaging Modules Wiki") for more details.
- **Color Map:** Control the [colormap](https://www.mathworks.com/help/matlab/ref/colormap.html "MATLAB docs") of captured images.

<img src="static/CC_captures/file_color_map.png" alt="Color Map" width="300"/>

- **Axes Layout:** Control the orientation of the imaging and experiment panels. Note, their sizes can be adjusted by dragging the divider between them (when both displayed).

<img src="static/CC_captures/file_axes_layout.png" alt="Axes Layout" width="350"/>

- **Manager Settings:** Access the editor for [manager settings](#manager-settings).
- **Logger Visible:** Reveal the logger window. If it is minimized, this won't expand it. It will only display it if it was closed.
- **Reset:** Close CommandCenter, unlock any locked file, then relaunch CommandCenter.
- **Git Pull:** Similar to reset, but also will remove CommandCenter from the MATLAB path (and all subdirectories) then perform a `git pull` before relaunching. Currently only supports pulling the `master` branch. If you were originally on the root path of the repo, you will be moved into a safe folder within the repo during all of this, then returned after finished.
- **Send Logs:** Immediately send new log entries to the logging server. This is done by default when the inactivity monitor triggers or CommandCenter is closed.

## Module Menus
_(Experiments, Stages\*\*, Imaging, Sources, Saving)_

See [module selection](#module-selection) for a few examples.

These menus are populated dynamically from the corresponding package in [Modules/+*](https://github.com/mwalsh161/CommandCenter/tree/master/Modules "Repo Location").
Any nested package is represented as a submenu for further organization.
Clicking on any module will result in loading (making a new instance _if_ necessary) for use in the left panel.
A check mark will appear next to any loaded modules.
Clicking on a module that is loaded (check marked) will result in unloading it and deleting the instance (even if the instance wasn't created when loading).

- The "Experiments" menu has an additional "New Module" option at the end which will use a template to construct necessary files with the correct contents.

\*\* The "Stages" menu will only list actively loaded modules in a disabled fashion.
The "Edit" option at the end opens up a UI to modify the loaded stages.
This is because the ordering of the stages matters ([more info](managers#stage-manager "Stage Manager Wiki")).

## Path Menu
The first set of options will be the set of configured paths that have already been created. Clicking on them will execute the instructions to transition the setup to that path.

<img src="static/CC_captures/paths.png" alt="Paths Menu" width="200"/>

Assuming paths exist, the other available options are (some might not exist if there are no defined paths yet):

**New Path:** Open a UI to create a new path and associated set of instructions. See the [path manager](managers#path-manager "Path Manager Wiki") for details.

> Step 1: You will first need to enter a name for the path; any ASCII string will do.
>
> <img src="static/CC_captures/new_path_name.png" alt="Path Name" width="330"/>

> Next, you will be presented with many menu options.
> The first set of these mirror the menus in CommandCenter and are intended to behave in a similar way.
> Once discussing how the module menus work, we will look at the last option "Function (no module)".
>
><img src="static/CC_captures/path_instructions.png" alt="Path Instructions" width="400"/> 

> Once you select a module, if input is required in the constructor, you will be presented with a dialog to fill these values.
> Remember, CommandCenter [modules are singleton](modules#module-singleton-behavior "Module Wiki"), so if this module is already loaded, you are simply grabbing that instance in this process, not generating a new one.
> **IMPORTANT** note: the values are as if you were typing in the console!
> This means that a char array must be enclosed in single quotes (as you can see below).
>
><img src="static/CC_captures/path_module_instantiation.png" alt="Path Module Instantiation" width="330"/>

> Once you have supplied the required inputs and the module can be instantiated/retrieved, you will be provided with a list of public methods provided by that module.
> Select the one you want to call and press "OK".
>
><img src="static/CC_captures/path_module_method.png" alt="Path Module Method" width="180"/>

> Similar to module instantiation, if input is necessary, you will be provided with the option to input it.
> **IMPORTANT** note: as with module instantiation, these values are interpreted as if you typed in the MATLAB console (hence the single quotes required for char arrays).
>
><img src="static/CC_captures/path_method_input.png" alt="Path Module Input" width="330"/>

> Now, you are asked if you would like to add another instruction.
> Pressing "No" will close all dialogs and save the path with the existing instructions.
> If you cancelled instruction entry or it errored and it resulted in no instructions, pressing "No" will cancel the whole process.
> Pressing "Yes" will always take you back to step 1.
>
><img src="static/CC_captures/path_add_instr.png" alt="Path Add Another Instructions" width="400"/> 

> The other option from step 1 is to selection "Function (no module)".
> This will result in a dialog opening to enter a MATLAB expression.
> As previously pointed out, this is just as if you were entering it on the MATLAB console.
>
><img src="static/CC_captures/path_function.png" alt="Path Function Call" width="270"/>
>
> Two very handy function calls:
>> The following call is useful when nothing needs to be done to switch paths.
>> Perhaps there is a beam splitter that sends your signal to this detector as well.
>> In that scenario, simply calling the following will result in doing "nothing".
>> ```matlab
>> drawnow()
>> ```
>
>> The following call is useful when the action required is all manual and the operator needs to perform a physical action on the setup.
>> This is quite common, for example if you need to rotate a polarizer or flip a flippable mirror.
>> In that scenario, pausing code evaluation is necessary until the action can be confirmed as complete:
>> ```matlab
>> questdlg('Flip the spectrometer mirror!','Action Required!','Done','Done')
>> ```
>> `questdlg` calls `uiwait` to pause code evaluation, and uses a `modal` figure which doesn't allow interaction with anything but the `questdlg` window.
>> Pressing "Done" (or closing with the "X") in the window will close it and resume operation.

**New Alias:** Create a new alias for an existing path.

> The new alias setup is much simpler.
> Enter the name you would like for the alias (again, any valid ASCII char array) and select an existing target path/alias.
>
><img src="static/CC_captures/path_alias.png" alt="Path Add Another Instructions" width="180"/> 

**Remove Path/Alias:** Remove an existing path or alias permanently. **Note** that aliases will **not** be cleaned up even if their target path gets removed!

**View All:** Open a viewer to inspect each path/alias and their associated set of instructions.

> The new alias setup is much simpler.
> Two examples below show a path highlighted which lists the actions taken on the right and an alias highlighted that indicate it is an alias and show the name of the path it is an alias for.
>
><img src="static/CC_captures/path_view.png" alt="Path Add Another Instructions" width="444"/> 

# Manager Settings
Long story short, [managers](managers "More Info") are responsible for linking the left panel UI controls to the loaded module methods.
The managers also take care of dynamically populating the top menu items.

Managers have their own (limited) set of preferences that can be accessed through the file menu:

<img src="static/CC_captures/file_manager_settings.png" alt="Manager Settings" width="350"/>

As with modules, these settings are persistent between sessions.
For example, the _imaging_ manager's settings panel looks like this:

<img src="static/CC_captures/imaging_manager_edit.png" alt="Imager Manager Settings" width="250"/>

Values changed are saved when the window is closed.
To understand what each property does, see the [managers page](managers "Managers Wiki").

# Module Selection
This is quite straight forward. Simply open the appropriate menu at the top of the application and navigate to the appropriate module.
The description of the [module menus](#module-menus)) describes this process.

Note, from a MATLAB perspective, nested [packages](https://www.mathworks.com/help/matlab/matlab_oop/scoping-classes-with-packages.html "MATLAB docs") will create submenus.

From a filesystem perspective, nested folders that begin with a "+" sign _are_ MATLAB packages, thus creating submenus.

>For example to load the package `Sources.msquared.SolsTiS`, located at [Modules/+Sources/+msquared/SolsTiS.m](https://github.com/mwalsh161/CommandCenter/blob/master/Modules/%2BSources/%2Bmsquared/SolsTiS.m "Repo Location") you would follow the menus as such and click on the "SolsTiS" option:
>
><img src="static/CC_captures/module_packages.png" alt="Module Packages" width="350"/>

>Stages are slightly different because it is possible for their motion to be coupled.
>This may be changed due to [issue 70](https://github.com/mwalsh161/CommandCenter/issues/70), specifically [this comment](https://github.com/mwalsh161/CommandCenter/issues/70#issuecomment-543313312).
>
> Regardless, the UI to select stages is fairly straightforward.
> You can add modules by selecting the stage of interest on the left and pressing the right arrow.
> Removing modules is similar; select the stage on the right and press the left arrow.
> The "used" stage modules can be re-ordered with the up and down arrows at the bottom of the right panel.
> Hitting continue will unload any loaded stage and load all selected stages (even if this requires unloading and reloading).
> Pressing the "X" at the top right of the window cancels the operation.
>
><img src="static/CC_captures/menu_edit_stage.png" alt="Stage Edit" width="280"/>

# Module Control
This section explains the various controls on the side panel.
- Each [manager](managers "Managers Wiki") (except the "Path" manager) gets their own section.
- Every manager except the "Experiment" manager is capable of having multiple modules loaded simultaneously.
- Every manager acts as the "go-between" for the GUI and the active module.
The link will be described below in their specific sections.
- The "active module" refers to the module whose name appears in the dropdown menu that is highlighted in <font color="#EF6464">red</font> below.
- The control panel can be "minimized" by clicking towards the top as indicated by the <font color="#8AB2E9">blue</font> region below.
- The length of the panel can be adjusted by dragging the bottom of the panel as indicated by the <font color="#CCB14C">gold</font> region below.
- Under the ROI setting (above the binning field) there is a faint white line the delineates the end of the common controls for that [type of module](Modules "Modules Wiki") and the custom [settings/preferences](Modules#settings "Module Settings Wiki") defined for the particular active module.
- _Typically_ the settings are the module's [prefs](modules#prefs "Module Prefs Wiki").
- A module's prefs are saved when the module is destroyed.
This occurs when you unselect a module that is loaded via the [menus](#modules-menu) or close CommandCenter entirely.

><img src="static/CC_captures/imaging_control.png" alt="Module Control Panel" width="250"/>

## Stages
References [StageManager](https://github.com/mwalsh161/CommandCenter/blob/master/Modules/Managers/StageManager.m "Repo Location") frequently.

- _Visualize_ Button -> `StageManager.show(...)`.
This opens up a figure with a 3D axis that represents the active stages and the current location of each of them.
It draws them in the order of their stacked order (keep an eye on [issue 70](https://github.com/mwalsh161/CommandCenter/issues/70)).
- 3-axis position setting: The value displayed to the left of the edit boxes is the stage's "local" position (e.g. not considering any other stages).
The editable values to the right correspond to where you want to move when clicking the _Move_ button.
If the _Relative_ checkbox is selected, this motion is relative to the stage's current position.
If not, the position is interpreted as the absolute position you want to set the stage.
- _Relative_ checkbox -> `StageManager.stage_rel(...)`.
If selected, it will disable the directional arrows on the right portion of the panel (since those are meant to be relative motion).
It also controls how the _Move_ button interprets the values in the 3-axis position inputs.
- _Move_/_Abort_/_ABORT_ Button: This button takes on multiple roles which are set in `StageManager.active_stage_moving_update()`.
    - _Move_ -> `StageManager.moveCallback` -> `StageManager.jog([dx,dy,dz])|move([x,y,z])` -> `Modules.Stage.move(x,y,z)`:
    Move either relative or absolute to location specified.
    Yes, there is a conditional jog/move call, but both do the appropriate calculation to call the module's `move` method.
    - _Abort_ -> `StageManager.abort(immediate=false)` -> `Modules.Stage.abort(false)`
    - _ABORT_ -> `StageManager.abort(immediate=true)` -> `Modules.Stage.abort(true)`: Depending on the stage module, this may not be different than _Abort_.

<img src="static/CC_captures/panel_stage.png" alt="Stages Panel" width="567"/>

## Imaging
Coming Soon

<img src="static/CC_captures/panel_image.png" alt="Imaging Panel" width="220"/>

## Sources
Coming Soon

<img src="static/CC_captures/panel_source.png" alt="Sources Panel" width="220"/>

## Experiment
Coming Soon

<img src="static/CC_captures/panel_experiment.png" alt="Experiment Panel" width="220"/>

## Save Settings
Coming Soon

<img src="static/CC_captures/panel_save.png" alt="Saving/Database Panel" width="220"/>

# Beyond the CommandCenter GUI
The only additional information that I will supply here is how you can interact with CommandCenter from the console.
While this shouldn't be necessary for most users, it can be handy.

After CommandCenter has been launched, a variable called `managers` is automatically added to your base workspace in MATLAB.
This is the container for all-things CommandCenter.
Every manager (many more details in the [managers page](managers "Managers Wiki")) has two property that are very useful for interacting with their loaded modules.
1. `obj.active_module`
2. `obj.modules`

Note the mapping of properties in `managers` to manager objects (and their associated menu):
- Path -> PathManager (Path Menu)
- DB -> DBManager (Saving Menu)
- Experiment -> ExperimentManager (Experiments Menu)
- Sources -> SourceManager (Sources Menu)
- Stages -> StageManager (Stages Menu)
- Imaging -> ImagingManager (Imaging Menu)

So, for example to get active module for the "Sources" manager, you would execute:
```matlab
my_active_source = managers.Sources.active_module;
```

The other properties are covered in the [managers page](managers#manager-container "Managers Wiki").