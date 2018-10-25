## CLARITY Data Package (General)

The following is a list of attributes contained in the general part of the descriptor.

### **name**
---
* Type: Character string without length restriction
* Multiplicity: 0... 1
* Obligation/Condition:
    * Frictionless Data: OPTIONAL
    * CLARITY: MANDATORY

A short url-usable (and preferably human-readable) name of the package. This MUST be lower-case and contain only alphanumeric characters along with ""."", ""_"" or ""-"" characters.<br/>
It will function as a unique identifier and therefore SHOULD be unique in relation to any registry in which this package will be deposited (and preferably globally unique).<br/>
The name SHOULD be invariant, meaning that it SHOULD NOT change when a data package is updated, unless the new package version should be considered a distinct package, e.g. due to significant changes in structure or interpretation.Version distinction SHOULD be left to the version property.<br/><br/>
As a corollary, the name also SHOULD NOT include an indication of time range covered.

### **id**
---
* Type: Character string without length restriction
* Multiplicity: 0... 1
* Obligation/Condition:
    * Frictionless Data: OPTIONAL
    * CLARITY: MANDATORY
* Description:






## CLARITY Data Package (Resource)
The following is a list of attributes contained in the general part of the descriptor.