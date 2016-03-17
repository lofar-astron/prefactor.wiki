# Welcome to the prefactor wiki!

For the time being the prefactor wiki for users is on the LOFAR wiki:  
[http://www.lofar.org/operations/doku.php?id=public:user_software:prefactor](http://www.lofar.org/operations/doku.php?id=public:user_software:prefactor)

The development related part of the wiki is here. (right now we only have the ToDo list)

## ToDo List:

### Pre factor
* RMwriter
* Write script for automatic flagging on the calibrator and the in the pipeline rerunning of the calibrator after this flagging
* TGSS global sky model (not really something to develop)
* Collect phase calibration solutions and fit to these and apply the fits (Reinout has script).
* Check fix for observations without continuous frequency coverage
* Move to NDPPP (waiting for NDPPP developments).

### Subtract pipeline
* Create a deep image by stacking 10subband images and use this image or catalog of this image to help create facets and avoid sources at the boundaries.  
https://github.com/lofar-astron/prefactor/issues/7
