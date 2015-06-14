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
Additional dependencies are listed at the module description.

## Modules overview #
