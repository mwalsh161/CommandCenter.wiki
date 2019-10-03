# Welcome to the CommandCenter wiki!

This document is meant to help you understand how to operate CommandCenter, develop new functionality and learn how some of the underlying code works.

There is a slack team dedicated to providing help and discussion with any aspect of the codebase. Feel free to request access: [commandcenter-dev.slack.com](https://commandcenter-dev.slack.com "slack page")

## Using CommandCenter
Hopefully the use is quite intuitive, but you can find a [short guide](Using-Command-Center) walking you through the various menus and controls. This won't cover use of a particular module. For that, you should reference the wiki page for that module.

While MATLAB is not super OS-dependent for most of its functionality, the graphics engine can be. As such, the GUI only displays well on a Windows. Everything *works* on other OS's, but it will be difficult to interact with the user interface (UI/GUI).

## Background/Terminology
CommandCenter is designed to be a modular framework for robust and quick development.
This section is certainly not necessary for using CommandCenter - it is intended for those interested in developing.
As such, there are a few underlying components that will be referenced frequently (familiarity with OOP concepts will significantly help):

 ### MATLAB (OOP) concepts
 - [**Package:**](https://www.mathworks.com/help/matlab/matlab_oop/scoping-classes-with-packages.html "MATLAB docs")
 a folder that begins with a "`+`" is interpreted as a package which gives everything in that folder its own namespace. For example, a function `foo` inside a folder called `+Modules` will need to be referenced via its package name `Modules.foo`. Packages can be nested.
 - [**Class Folders:**](https://www.mathworks.com/help/matlab/matlab_oop/organizing-classes-in-folders.html "MATLAB docs")
 a folder that begins with an "`@`" is interpreted as a class folder. While this may seem similar to a package, they are fundamentally different. A class folder must have the `classdef` file inside. All other function files are class methods. This is a convenient way to split a very long `classdef` file into multiple files.
 - [**Class Property:**](https://www.mathworks.com/help/matlab/matlab_oop/specifying-properties.html "MATLAB docs")
 classes can define a set of properties (optionally with [attributes](https://www.mathworks.com/help/matlab/matlab_oop/property-attributes.html "MATLAB docs") declared) that can be thought of as variables associated with that class.
 - [**Inheritance:**](https://www.mathworks.com/help/physmod/simscape/lang/subclassing-and-inheritance.html "MATLAB docs")
a class may inherit properties and methods from other classes (called the superclasses). This is a very important fundamental concept of OOP and building module frameworks.
 - [**Abstract classes:**](https://www.mathworks.com/help/matlab/matlab_oop/abstract-classes-and-interfaces.html "MATLAB docs")
 classes that are designed to be inherited (e.g. superclasses) have the additional ability to define "abstract" properties and/or methods. If a subclass inherits such a superclass it *must* explicitly define those abstract components.

 ### Unique to this codebase
 - [**Module:**](Modules) at its most basic form, a module is a class that is meant to provide control over some aspect of an experiment (e.g. a laser, camera and database/filesystem).
    - [**Prefs:**](Modules#prefs) a module can define a set of prefs (which are class properties) that get saved between MATLAB sessions. This is a way to provide persistent memory from reloading modules to rebooting the computer. The way they are used is entirely up to the module.
    - [**Settings:**](Modules#settings) the graphical interface provides two parts to the settings panel. The first part is shared with all modules of a given type (e.g. turning a source on/off) and enforced by the abstract superclass. The rest is dedicated to custom settings declared by the module. These are some set of the module's properties. For the most part, these are exactly the set of prefs.
 - [**Manager:**](Managers) a manager is a class that has the responsibility of providing the link between modules and the CommandCenter graphical interface.