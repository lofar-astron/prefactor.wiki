# The Pipelines of prefactor

**prefactor** contains pipeline parsets for the two tasks needed to prepare the data for facet-calibration:

- **Pre-Facet-Cal** Processing the (amplitude-)calibrator, gain transfer to the target, and direction-independent calibration of the target. 
- **Initial-Subtract** Imaging the full FoV (and 1st side-lobe), generating a sky-model, and subtracting it from the visibilities.

It also contains some outdated and/or specialized parsets.

## Pre-Facet-Cal

Since version 2 this is split into two parsets: one for processing the calibrator data, and one for processing the target data. 

##### Pre-Facet-Cal.parset

For those that want to run both parts together there is a parset for a pipeline that calls both parts in turn. For normal users this is **deprecated** because it is recommended to inspect the results of the calibrator part of the pipeline - and possibly re-run this part if needed.  
There are a couple of bugs in the latest release of the genericpipeline, that prevent this parset from working properly. See [LOFAR-issue 10003](https://support.astron.nl/lofar_issuetracker/issues/10003) for more information. (Or here: [#99](https://github.com/lofar-astron/prefactor/issues/99))

##### Pre-Facet-Calibrator.parset

The pipeline parset to process the calibrator is called `Pre-Facet-Calibrator.parset`. This pipeline pre-processes and calibrates the calibrator data, and then uses the gain solution to do clock-TEC separation, compute average gain amplitudes etc. The result are averaged calibration values that can be applied to the target data of the observation.  
It is explained in more detail in [[The Calibrator Pipeline|documentation:-calibrator]]. 

##### Pre-Facet-Target.parset

The pipeline parset to apply the gains to the target data and do the direction independent calibration is called `Pre-Facet-Target.parset`. In addition to the gain solutions from the calibrator it also applies ionospheric RM corrections from RMextract to the target data. It does no demixing, but flags data where strong A-Team contributions are predicted. It finishes with the direction-independent phase calibration of the data on a skymodel that has to be supplied by the user.  
In order to apply the RM corrections it needs access to so-called _IONEX-files_ with data about the ionospheric electron content. These files can be downloaded from within the pipeline, or on machines where that is not possible (like [JURECA](http://www.fz-juelich.de/ias/jsc/EN/Expertise/Supercomputers/JURECA/JURECA_node.html) at the FZ Juelich) you can download the _IONEX-files_ with the tool `download_IONEX.py` that comes with prefactor. More details in: [Download IONEX-files](https://github.com/lofar-astron/prefactor/wiki/documentation:-target#download-ionex-files)  
It is explained in more detail in [[The Target Pipeline|documentation:-target]]

## Initial-Subtract

The Initial-Subtract pipeline picks up where the Pre-Facet-Cal ends. The target data is imaged first with high resolution, the model from that is subtracted from the visibilities, and the resulting visibilities are imaged with lower resolution. The model from that is again subtracted from the visibilities, so that one ends with the residual visibilities and the merged skymodels for the full FoV. This data is then ready for processing with [[Factor|https://github.com/lofar-astron/factor]].  

This pipeline currently exist in two versions:

- `Initial-Subtract.parset` Which images each 2 MHz band separately
- `Initial-Subtract-Deep.parset` Which uses WSClean to make a combined image of all data to get deeper images but which is less computationally efficient.

It is planned to make the latter more flexible so that both behaviours can be obtained just with different parameter settings.

The pipeline is explained in more detail in [[The Initial-Subtract Pipeline|documentation:-initsubtract]]

## Deprecated Pipelines

There are some experimental pipeline parsets in prefactor. Use them at your own risk!

### Experimental Pipelines
* Pre-Facet-Calibrator-RawSingle.parset : A version of a pre-facet calibrator pipeline to work on raw (non NDPPP'ed) data
* Pre-Facet-Calibrator-RawCombine.parset : A version of a pre-facet calibrator pipeline to work on raw (non NDPPP'ed) data that does the subband concatenating in the first NDPPP step. (To reduce the number of files on systems where this is a problem, e.g. JURECA.)
* Pre-Facet-Target-RawSingle.parset : A version of a pre-facet target pipeline to work on raw (non NDPPP'ed) data
* Pre-Facet-Target-RawCombine.parset : A version of a pre-facet target pipeline to work on raw (non NDPPP'ed) data that does the subband concatenating in the first NDPPP step.
* Simple-Selfcal.parset : As the name says, an experimental selfcal pipeline.


