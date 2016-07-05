# The Pipelines of prefactor

**prefactor** contains pipeline parsets for the two tasks needed to prepare the data for facet-calibration:

- **Pre-Facet-Cal** Processing the (amplitude-)calibrator, gain transfer to the target, and direction-independent calibration of the target. 
- **Initial-Subtract** Imaging the full FoV (and 1st side-lobe), generating a sky-model, and subtracting it from the visibilities.

It also contains some outdated and/or specialized parsets.

## Pre-Facet-Cal

Since version 2 this is split into two parsets: one for processing the calibrator data, and one for processing the target data. 

##### Pre-Facet-Cal.parset

For those that want to run both parts together there is a parset for a pipeline that calls both parts in turn. For normal users this is deprecated.

##### Pre-Facet-Calibrator.parset

The pipeline parset to process the calibrator is called `Pre-Facet-Calibrator.parset` and is explained in more detail in [[The Calibrator Pipeline|documentation:-calibrator]]. 

##### Pre-Facet-Target.parset

The pipeline parset to apply the gains to the target data and do the direction independent calibration is called `Pre-Facet-Target.parset` and is explained in more detail in [[The Target Pipeline|documentation:-target]]


## Initial-Subtract

[[The Initial-Subtract Pipeline|documentation:-initsubtract]]

