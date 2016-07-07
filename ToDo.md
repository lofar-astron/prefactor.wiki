# This is outdated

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
