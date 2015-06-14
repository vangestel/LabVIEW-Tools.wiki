Welcome to the LabVIEW-Tools wiki!

The LabVIEW tools repository contains an assortment of productivity tools and code samples for LabVIEW application development.

## General information #
### LabVIEW version info
All LabVIEW files have been compiled using LabVIEW version 2013 SP1 (32bit).

### Accessibility
Each module has its own LabVIEW library file, which is accessible individually or through the Tools project file.

### Programming philosophies
The modules heavily rely on object oriented programming. Code encapsulation is probably the main paradigm.
The main class of each module has an interface to be called by reference (constructor/destructor and some accessors), instead of the LabVIEW default by value.
The modules are not meant to be standalone, but rather serve as a contained functionality which can be easily integrated in larger applications.

### Project state
Most modules come with basic working examples. Not all functionality is guaranteed to work.
Coherent documentation is virtually non-existent at this point. Some APIs are documented using vi descriptions and auto-generated documentation. This repository is mainly for personal use, but you are welcome to try and make sense of the code!

### Dependencies
Several vi's use the extended system ui controls, available [here](http://sine.ni.com/nips/cds/view/p/lang/en/nid/209118).
Additional dependencies are listed in the module description.

## Modules overview #
### ModuleCommunication # 
This is collection of three modules: a server, a client and a message API. The server is to be configured as the main application, which starts clients automatically or by user action. The active clients are displayed in the UI. Multiple clients of the same type can be started, if the client is configured to support this. A maximum number of simultaneously active clients can be specified in the server configuration. The server communicates bi-directionally with active clients through a queue structure using message objects (one server queue, one unique-named queue per client). The client activity is continuously monitored using heartbeat messages. A log of selected messages is presented in the server UI. Messages are configured as children of the Message class. Message processing and response logic is contained within the client (except for heartbeat messages).

### Template-class-by-refence #
This is a class with basic methods for a by-reference design, using a data value reference of the class object.

### Utilities - Settingsfile #
This is an interface to store and load application configuration data in a settings file. Methods are available for .ini files, .xml files (LabVIEW format) and binary files using a type definition of the configuration data.
UI controls can be directly read or written to.

### Utilities - PaneToggle #
This class allows to build a library of the panes in a UI, with the associated splitters and their visible/hidden positions. Presents an interface to show/hide a specific pane by referring to it by its name. Also has functionality to set each pane to specific state at startup.

### Utilities - Error-handling #
This module provides functionality for centralized error handling and logging through the use of user events. It also contains an interface for custom error messages, with (optional) language support.

### Hardware - EC100 #
This modules contains an implementation of the API for a Cambridge Technology ScanMaster 1000 laser controller. Both the .NET and TCP communications APIs are almost completely implemented, including the registration of .NET callback events as user events. Some example implementations and auto-generated documentation is included.
Additional dependencies: CTI EC1000 driver.
