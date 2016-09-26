## Welcome to the KiCad Footprint Wizards repository

This repository contains footprint wizards to be used within [KiCad EDA](http://www.kicad-pcb.org) software to generate PCB footprints parametrically using a set of defined parameters.

### Defining Parameters
Footprint wizards are written in Python and are simple to develop. Each footprint wizard defines a number of footprint parameters, which are organised into categories called "Pages". [Read further on footprint parameters](https://github.com/KiCad/Footprint_Wizards/wiki/Footprint-Parameters)

### Minimum Wizard Requirements
To greatly simplify development of custom footprint wizards, the FootprintWizard base class is provided, and only a handful of simple functions need to be written for each wizards. [Read further on minimum wizard requirements](https://github.com/KiCad/Footprint_Wizards/wiki/Minimum-Wizard-Requirements)

### Drawing Aids
The FootprintWizardDrawingAids class provides simple yet powerful drawing tools for constructing footprints. [Read further on available drawing tools](https://github.com/KiCad/Footprint_Wizards/wiki/Drawing-Functions)

### Migrating Older Wizards
Older footprint wizards may require some slight tweaks to make them work with the updated wizard interface. [Read more here](https://github.com/KiCad/Footprint_Wizards/wiki/Updating-Older-Wizards)