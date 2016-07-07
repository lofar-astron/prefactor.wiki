# Welcome to the prefactor wiki!

**prefactor** consists of parsets for the [[http://www.astron.nl/citt/genericpipeline/| genericpipeline ]] that do the first calibration of LOFAR data. Originally in order to prepare said data for the Factor facet calibration (https://github.com/lofar-astron/factor), but also useful if you don't plan to run Factor.

It includes:
  * clock-TEC separation with transfer of clock from the calibrator to the target
  * some flagging and averaging of amplitude solutions
  * diagnostic plots
  * ionospheric RM correction with RMextract
  * documentation in the coockbook and on these wiki pages

The documentation below is work in progress! It will focus on version 2 of prefactor.  
The "old" documentation can be found at: <http://www.lofar.org/operations/doku.php?id=public:user_software:prefactor>

## Documentation
1. [[Installation & Setup|documentation:-installation]]
1. [[Running a Pipeline|documentation:-usage]]
1. [[The Pipelines|documentation:-pipelines]]
  1. [[The Calibrator Pipeline|documentation:-calibrator]]
    1. [[Checking the Diagnostic Plots|documentation:-diagnostic-plots]]
  1. [[The Target Pipeline|documentation:-target]]
  1. [[The Initial-Subtract Pipeline|documentation:-initsubtract]]
1. [[Tutorial: running prefactor|documentation:-Tutorial]]
1. [[Usage Notes|documentation:-notes]]
1. [[FAQ|documentation: faq]]


- [[ToDo List|todo]]


## ToDo List:

### Items to be tested:
* Check if the handling of non-continuous frequency coverage in **v2.0-devel** is O.K.
* Check if clock-TEC separation is done better in LoSoTo than in the scripts.

### Pre Facet Calibration Pipeline
* Apply predicted Faraday rotation from RMwriter 
* Write script for automatic flagging on the calibrator and the in the pipeline rerunning of the calibrator after this flagging
* Add a script to generate a TGSS sky model
* Collect phase calibration solutions and fit to these and apply the fits in the target data (Reinout has script).
* Move to NDPPP (waiting for NDPPP developments)  
  Already being worked on. Waiting for multi-channel solve (**Solve.CellSize.Freq > 1**) in NDPPP gaincal. 

### Initial Subtract Pipeline
* Create a deep image by stacking 10subband images and use this image or catalog of this image to help create facets and avoid sources at the boundaries.  
  Will probably use wideband WSClean instead, see also: https://github.com/lofar-astron/prefactor/issues/7
